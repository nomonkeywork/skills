# Users collection with roles

A starting point for an admin-only users collection with two roles. Adjust the roles, but keep the field-level access on `roles`. Without it, any logged-in user can make themselves admin via `PATCH /api/users/:id`.

## `src/access/index.ts`

```ts
import type { Access, FieldAccess } from 'payload'
import type { User } from '@/payload-types'

const isAdminUser = (user: unknown) => Boolean((user as User | null)?.roles?.includes('admin'))

export const anyone: Access = () => true
export const authenticated: Access = ({ req: { user } }) => Boolean(user)
export const admin: Access = ({ req: { user } }) => isAdminUser(user)
export const adminField: FieldAccess = ({ req: { user } }) => isAdminUser(user)

/** Admins see everyone; other users only themselves. */
export const adminOrSelf: Access = ({ req: { user } }) => {
  if (!user) return false
  if (isAdminUser(user)) return true
  return { id: { equals: user.id } }
}
```

## `src/collections/Users.ts`

```ts
import type { CollectionConfig } from 'payload'
import { admin, adminField, adminOrSelf } from '@/access'

export const Users: CollectionConfig = {
  slug: 'users',
  admin: { useAsTitle: 'email', defaultColumns: ['email', 'roles'] },
  auth: {
    tokenExpiration: 60 * 60 * 8,
    maxLoginAttempts: 5,
    lockTime: 10 * 60 * 1000,
    cookies: { secure: process.env.NODE_ENV === 'production', sameSite: 'Lax' },
  },
  access: {
    // Anyone may create only while no user exists (the first-user flow); after that, admins only.
    create: async ({ req }) => {
      if (req.user) return Boolean(req.user.roles?.includes('admin'))
      const { totalDocs } = await req.payload.count({ collection: 'users', req })
      return totalDocs === 0
    },
    read: adminOrSelf,
    update: adminOrSelf,
    delete: admin,
    admin: ({ req: { user } }) => Boolean(user), // who may open /admin at all
  },
  fields: [
    { name: 'name', type: 'text' },
    {
      name: 'roles',
      type: 'select',
      hasMany: true,
      options: ['admin', 'editor'],
      defaultValue: ['editor'],
      required: true,
      saveToJWT: true, // available on req.user without a DB read
      access: { create: adminField, update: adminField },
    },
  ],
  hooks: {
    // Field access already removed `roles` sent by non-admins (in beforeValidate, which runs before this hook).
    // The very first user becomes admin, so the create-first-user flow ends with a usable account.
    beforeChange: [
      async ({ data, operation, req }) => {
        if (operation !== 'create') return data
        const { totalDocs } = await req.payload.count({ collection: 'users', req })
        return totalDocs === 0 ? { ...data, roles: ['admin'] } : data
      },
    ],
  },
}
```

After you add or change fields, run `payload generate:types` so `User['roles']` exists. On a migration-managed Postgres DB, run `payload migrate:create` too. Schema push doesn't run in production.

## Content collections

Give every collection explicit access. The Payload default is "any logged-in user may do everything":

```ts
access: {
  read: publishedOrAuthenticated, // or anyone
  create: authenticated,
  update: authenticated,
  delete: admin,
}
```

## Frontend members (not admins)

If site visitors log in too, give them their **own** auth collection (e.g. `customers`) with `access.admin: () => false`. Don't add a role to `users`. Separate collections keep admin access, token expiry and lockout independent, and a bug in member access can't hand out admin rights.

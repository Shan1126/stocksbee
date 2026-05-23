# database.md — MongoDB / Mongoose Guide (load when touching schemas)

## Schema conventions
```ts
// src/models/User.ts
import { Schema, model, Document } from 'mongoose'

export interface IUser extends Document {
  email: string
  passwordHash: string
  role: 'admin' | 'member'
  isActive: boolean
  createdAt: Date
  updatedAt: Date
}

const userSchema = new Schema<IUser>(
  {
    email:        { type: String, required: true, unique: true, lowercase: true, trim: true },
    passwordHash: { type: String, required: true, select: false }, // never returned by default
    role:         { type: String, enum: ['admin', 'member'], default: 'member' },
    isActive:     { type: Boolean, default: true },
  },
  {
    timestamps: true,          // adds createdAt, updatedAt
    toJSON: { virtuals: true },
    toObject: { virtuals: true },
  }
)

// Indexes
userSchema.index({ email: 1 })
userSchema.index({ role: 1, isActive: 1 })

export const User = model<IUser>('User', userSchema)
```

## Soft delete pattern
- Add `isActive: Boolean` (default true) to schemas that need soft delete
- Services filter by `{ isActive: true }` by default
- Delete controller sets `{ isActive: false }` instead of `Model.deleteOne()`

## Query conventions
```ts
// Always use lean() for reads (returns plain JS objects, faster)
const users = await User.find({ isActive: true }).lean()

// Select only needed fields
const user = await User.findById(id).select('email role').lean()

// Exclude sensitive fields (passwordHash has select:false — still need to be explicit)
const user = await User.findById(id).select('-passwordHash').lean()
```

## Indexing rules
- Index every field used in `.find()` filter conditions
- Compound index for fields always queried together
- Text index for full-text search fields
- Run `db.collection.getIndexes()` to audit before deploying

## Seed / migration approach
- Seeds: `src/scripts/seed.ts` — run with `npm run seed`
- No migration framework — document breaking schema changes in `decisions.md`
- For production changes: add new fields as optional, backfill separately, then enforce required

## Mongoose plugins (add to every schema)
```ts
import mongoosePaginate from 'mongoose-paginate-v2'
userSchema.plugin(mongoosePaginate)
```

# Advanced TypeScript (for NestJS)

## Topics

1. [Generics](#1-generics)
2. [Generic Constraints](#2-generic-constraints)
3. [Generic Interface and Class](#3-generic-interface-and-class)
4. [keyof](#4-keyof)
5. [typeof](#5-typeof)
6. [Utility Types](#6-utility-types)
7. [Utility Types in DTOs](#7-utility-types-in-dtos)
8. [Type Narrowing](#8-type-narrowing)
9. [Discriminated Unions](#9-discriminated-unions)
10. [Custom Type Guards](#10-custom-type-guards)
11. [Mapped Types](#11-mapped-types)
12. [Conditional Types](#12-conditional-types)
13. [Quick Revision](#13-quick-revision)

---

## 1. Generics

**What:** a placeholder for a type. The real type is decided when you use it.

**Problem:** the same function repeated for every type.

```ts
function firstNumber(items: number[]): number | undefined {
  return items[0];
}

function firstString(items: string[]): string | undefined {
  return items[0];
}
```

**Solution:** one function with `T`.

```ts
function getFirst<T>(items: T[]): T | undefined {
  return items[0];
}

getFirst([10, 20]);  // T is number
getFirst(['Rahul']); // T is string
```

**Why not `any`?** With `any` you lose the type. With `T` you keep it.

**In NestJS:** you already use generics every day.

```ts
Promise<User>
Repository<User>
configService.get<string>('DB_HOST')
```

[⬆ Topics](#topics)

---

## 2. Generic Constraints

**What:** accept any type, but only if it has what you need. Use `extends`.

```ts
function getId<T extends { id: number }>(item: T): number {
  return item.id;
}

getId({ id: 1, name: 'Sourav' }); // ok
// getId({ name: 'Sourav' });     // error: id is missing
```

Here `extends` means "must have this shape". It is not class inheritance.

**In NestJS:** one helper for any list of entities.

```ts
function toMapById<T extends { id: number }>(items: T[]): Map<number, T> {
  return new Map(items.map((item) => [item.id, item]));
}

// works for users, orders, products...
```

[⬆ Topics](#topics)

---

## 3. Generic Interface and Class

**Interface:** one response shape for every module.

```ts
interface ApiResponse<T> {
  success: boolean;
  message: string;
  data: T;
}

interface PaginatedResponse<T> {
  items: T[];
  total: number;
  page: number;
}

// User module    → ApiResponse<User>
// Product module → PaginatedResponse<Product>
```

**Class:** this is the base of the repository pattern. Write the common code once.

```ts
abstract class BaseRepository<T extends { id: number }> {
  protected items: T[] = []; // a real project would use a database here

  async findById(id: number): Promise<T | null> {
    return this.items.find((item) => item.id === id) ?? null;
  }

  async create(item: T): Promise<T> {
    this.items.push(item);
    return item;
  }
}

interface User {
  id: number;
  email: string;
}

@Injectable()
export class UserRepository extends BaseRepository<User> {
  // only write what is special for users
  async findByEmail(email: string): Promise<User | null> {
    return this.items.find((user) => user.email === email) ?? null;
  }
}
```

`UserRepository` gets `findById` and `create` for free, already typed for `User`.

**Remember:** generics are checked only at compile time. They do not validate API data.

[⬆ Topics](#topics)

---

## 4. keyof

**What:** gives all the keys of a type as a union.

```ts
interface User {
  id: number;
  name: string;
  age: number;
}

type UserKey = keyof User; // 'id' | 'name' | 'age'
```

**With generics:** read a property safely.

```ts
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user: User = { id: 1, name: 'Sourav', age: 28 };

getProperty(user, 'name');     // string
// getProperty(user, 'email'); // error: no such key
```

`T[K]` means "the type of that key".

**In NestJS:** allow sorting only by real fields.

```ts
function sortBy<T>(items: T[], key: keyof T): T[] {
  return [...items].sort((a, b) => (a[key] > b[key] ? 1 : -1));
}

sortBy([user], 'age');
// sortBy([user], 'salary'); // error
```

**Remember:** a sort field that comes from a query string still needs a runtime check, such as `@IsIn(['name', 'age'])`.

[⬆ Topics](#topics)

---

## 5. typeof

**What:** `typeof` has two different uses.

| Where | What it does |
|---|---|
| In normal code | Checks the type at runtime: `typeof x === 'string'` |
| In a type | Copies the type of a variable |

```ts
const dbConfig = {
  host: 'localhost',
  port: 5432,
};

type DbConfig = typeof dbConfig; // { host: string; port: number }
```

You don't write the type by hand, so the two can never go out of sync.

**`keyof typeof` together:** get a union from an object.

```ts
const PLANS = {
  free: 0,
  pro: 499,
  business: 999,
} as const;

type Plan = keyof typeof PLANS;             // 'free' | 'pro' | 'business'
type PlanPrice = (typeof PLANS)[Plan];      // 0 | 499 | 999

function getPrice(plan: Plan): number {
  return PLANS[plan];
}
```

**In NestJS:** useful for plans, queue names, event names and config objects.

[⬆ Topics](#topics)

---

## 6. Utility Types

**What:** ready-made tools that build a new type from an existing one.

```ts
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
}
```

| Utility | What it does | Example use |
|---|---|---|
| `Partial<User>` | All fields optional | Update |
| `Required<User>` | All fields required | Final config |
| `Readonly<User>` | All fields readonly | Data that should not change |
| `Pick<User, 'id' \| 'name'>` | Keep only these fields | Small response |
| `Omit<User, 'password'>` | Remove these fields | Safe response |
| `Record<K, V>` | Object with keys `K` and values `V` | Lookup table |
| `ReturnType<typeof fn>` | What a function returns | Reuse a result type |
| `Awaited<Promise<User>>` | The value inside a Promise | Async results |

**Omit:** never return the password.

```ts
type SafeUser = Omit<User, 'password'>;

function toSafeUser(user: User): SafeUser {
  const { password, ...safeUser } = user;
  return safeUser;
}
```

**Record:** every key must be present.

```ts
type OrderStatus = 'pending' | 'paid' | 'cancelled';

const statusMessage: Record<OrderStatus, string> = {
  pending: 'Waiting for payment',
  paid: 'Payment received',
  cancelled: 'Order cancelled',
}; // error if you forget one
```

**Remember:** `Omit` only changes the type. It does not delete the field from the real object, so you must remove it yourself as in `toSafeUser`.

[⬆ Topics](#topics)

---

## 7. Utility Types in DTOs

**Problem:** `Partial<CreateUserDto>` is only a type. It is gone at runtime, so validation does not work.

```ts
// Wrong: the body will not be validated
@Patch(':id')
update(@Body() dto: Partial<CreateUserDto>) {}
```

**Solution:** NestJS gives you the same tools as real classes. They keep the validation rules.

```ts
import { PartialType, PickType, OmitType } from '@nestjs/mapped-types';

export class CreateUserDto {
  @IsString()
  name: string;

  @IsEmail()
  email: string;

  @MinLength(8)
  password: string;
}

export class UpdateUserDto extends PartialType(CreateUserDto) {}
export class LoginDto extends PickType(CreateUserDto, ['email', 'password']) {}
export class ProfileDto extends OmitType(CreateUserDto, ['password']) {}
```

| TypeScript (types only) | NestJS (real class, validates) |
|---|---|
| `Partial` | `PartialType` |
| `Pick` | `PickType` |
| `Omit` | `OmitType` |
| `A & B` | `IntersectionType` |

**Tip:** if you use Swagger, import these from `@nestjs/swagger` instead, so the API docs are correct too.

[⬆ Topics](#topics)

---

## 8. Type Narrowing

**What:** check the value, and TypeScript understands the exact type after that.

**`typeof`** is for basic types:

```ts
function format(value: string | number): string {
  if (typeof value === 'string') {
    return value.toUpperCase(); // string here
  }
  return value.toFixed(2); // number here
}
```

**`instanceof`** is for classes:

```ts
function getStatus(error: unknown): number {
  if (error instanceof HttpException) {
    return error.getStatus();
  }
  return 500;
}
```

**`in`** is for checking if a property exists:

```ts
type CardPayment = { cardNumber: string };
type UpiPayment = { upiId: string };

function describe(payment: CardPayment | UpiPayment): string {
  if ('upiId' in payment) {
    return `UPI: ${payment.upiId}`;
  }
  return `Card: ${payment.cardNumber.slice(-4)}`;
}
```

**In NestJS:** `instanceof` is the most common one, in exception filters and `catch` blocks.

**Watch out:** `typeof null` is `'object'`, so check for `null` separately.

**Remember:** prefer narrowing over `as`. Narrowing really checks the value, `as` does not.

[⬆ Topics](#topics)

---

## 9. Discriminated Unions

**What:** a union where every type has one common field, such as `status`. Checking that field tells TypeScript which type it is.

```ts
type PaymentResult =
  | { status: 'success'; transactionId: string }
  | { status: 'failed'; reason: string }
  | { status: 'pending'; retryAfter: number };

function getMessage(result: PaymentResult): string {
  switch (result.status) {
    case 'success':
      return `Paid: ${result.transactionId}`;
    case 'failed':
      return `Failed: ${result.reason}`;
    case 'pending':
      return `Try again in ${result.retryAfter}s`;
  }
}
```

**Why it is better than optional fields:**

```ts
// Bad: a "success" without a transactionId is allowed
type BadResult = {
  status: string;
  transactionId?: string;
  reason?: string;
};
```

**In NestJS:** great for payment results, webhook events and queue jobs.

```ts
type WebhookEvent =
  | { type: 'payment.success'; orderId: string }
  | { type: 'payment.refunded'; orderId: string; amount: number };

@Injectable()
export class WebhookService {
  handle(event: WebhookEvent): string {
    if (event.type === 'payment.refunded') {
      return `Refund ${event.amount} for ${event.orderId}`;
    }
    return `Order ${event.orderId} is paid`;
  }
}
```

[⬆ Topics](#topics)

---

## 10. Custom Type Guards

**What:** your own check function. `value is User` tells TypeScript what a `true` result means.

```ts
interface User {
  id: number;
  email: string;
}

function isUser(value: unknown): value is User {
  return (
    typeof value === 'object' &&
    value !== null &&
    'id' in value &&
    typeof value.id === 'number' &&
    'email' in value &&
    typeof value.email === 'string'
  );
}
```

**In NestJS:** check data from an external API before you use it.

```ts
async function fetchUser(url: string): Promise<User> {
  const response = await fetch(url);
  const data: unknown = await response.json();

  if (!isUser(data)) {
    throw new BadGatewayException('Invalid user data');
  }

  return data; // User
}
```

**Remember:**
- TypeScript trusts your check. If the check is wrong, the type is wrong.
- For big objects, use `class-validator` or Zod instead of writing it by hand.
- A type guard is not a NestJS guard. A NestJS guard (`CanActivate`) decides if a request is allowed.

[⬆ Topics](#topics)

---

## 11. Mapped Types

**What:** loop over the keys of a type to make a new type. `Partial` and `Readonly` are built this way.

```ts
type MyPartial<T> = {
  [K in keyof T]?: T[K];
};
```

Read it as: "for every key `K` in `T`, make it optional and keep its type."

**In NestJS:** one on/off flag for every feature.

```ts
type Feature = 'email' | 'sms' | 'push';

type FeatureFlags = {
  [K in Feature]: boolean;
};

const flags: FeatureFlags = { email: true, sms: false, push: true };
```

You will mostly use the ready-made ones. Just know how to read it.

[⬆ Topics](#topics)

---

## 12. Conditional Types

**What:** an `if / else` for types.

```ts
type IsString<T> = T extends string ? 'yes' : 'no';

type A = IsString<string>; // 'yes'
type B = IsString<number>; // 'no'
```

**`infer`:** pull out a type from inside another type.

```ts
type Unwrap<T> = T extends Promise<infer U> ? U : T;

type Name = Unwrap<Promise<string>>; // string
```

`Awaited` and `ReturnType` use the same idea.

**In NestJS:** you rarely write these in app code. You see them inside library types.

[⬆ Topics](#topics)

---

## 13. Quick Revision

| Topic | One line | NestJS use |
|---|---|---|
| Generics `<T>` | Placeholder for a type | `ApiResponse<T>`, `Repository<User>` |
| `T extends X` | T must have this shape | Base repository |
| `keyof` | Keys as a union | Safe sort fields |
| `typeof` (in a type) | Copy a variable's type | Config objects |
| `keyof typeof` | Union from an object | Plans, queue names |
| `Omit` / `Pick` | Remove / keep fields | Hide the password |
| `Record` | Keys and values | Status messages |
| `PartialType` | `Partial` that validates | Update DTO |
| Narrowing | Check, then use | `instanceof HttpException` |
| Discriminated union | One common field decides | Payment result, webhooks |
| Type guard `is` | Your own check function | External API data |
| Mapped type | Loop over keys | Feature flags |
| Conditional type | `if / else` for types | Mostly in libraries |

**Most important:**
- Use `Partial`, `Pick` and `Omit` for types, but `PartialType`, `PickType` and `OmitType` for DTOs.
- Prefer narrowing over `as`.

[⬆ Topics](#topics)

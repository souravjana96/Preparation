# OOP in TypeScript (for NestJS)

Most examples use one **payment system**, so you can see how the topics connect.

## Topics

1. [Classes and Objects](#1-classes-and-objects)
2. [Constructors](#2-constructors)
3. [Access Modifiers](#3-access-modifiers)
4. [Getters and Setters](#4-getters-and-setters)
5. [Encapsulation](#5-encapsulation)
6. [Inheritance (extends)](#6-inheritance-extends)
7. [super and override](#7-super-and-override)
8. [Abstraction (abstract class)](#8-abstraction-abstract-class)
9. [Interfaces in OOP (implements)](#9-interfaces-in-oop-implements)
10. [extends vs implements](#10-extends-vs-implements)
11. [Abstract Class vs Interface](#11-abstract-class-vs-interface)
12. [Polymorphism](#12-polymorphism)
13. [Static](#13-static)
14. [Full Example: Payment System](#14-full-example-payment-system)
15. [Most Used Combinations](#15-most-used-combinations)
16. [Quick Revision](#16-quick-revision)

---

## 1. Classes and Objects

**What:** a class is a blueprint. An object is the real thing made from it.

```ts
class Payment {
  amount: number = 0;
  status: string = 'pending';

  markPaid(): void {
    this.status = 'paid';
  }
}

const payment = new Payment(); // object
payment.amount = 500;
payment.markPaid();
```

`this` means "the current object".

**In NestJS:** controllers, services, DTOs, entities and guards are all classes. For services, NestJS calls `new` for you.

```ts
@Injectable()
export class PaymentService {
  getStatus(): string {
    return 'ok';
  }
}
// You never write: new PaymentService()
```

[⬆ Topics](#topics)

---

## 2. Constructors

**What:** runs once, when the object is created. Use it to set the starting values.

```ts
class Payment {
  amount: number;

  constructor(amount: number) {
    this.amount = amount;
  }
}

const payment = new Payment(500);
```

**Short way:** write the modifier in the constructor, and TypeScript creates the field for you.

```ts
class Refund {
  constructor(public amount: number) {}
}
```

**In NestJS:** this short way is how you inject services.

```ts
@Injectable()
export class OrderService {
  constructor(private readonly paymentService: PaymentService) {}

  checkout(): string {
    return this.paymentService.getStatus();
  }
}
```

NestJS sees that `OrderService` needs `PaymentService`, creates it and passes it in. This is **dependency injection**.

**Remember:** don't do async work in a constructor. Use `onModuleInit()` for that.

[⬆ Topics](#topics)

---

## 3. Access Modifiers

**What:** control who can use a field or method.

| Modifier | Same class | Child class | Outside |
|---|---|---|---|
| `public` (default) | ✅ | ✅ | ✅ |
| `protected` | ✅ | ✅ | ❌ |
| `private` | ✅ | ❌ | ❌ |

```ts
class PaymentGateway {
  public name = 'stripe';
  protected currency = 'INR';
  private apiKey = 'secret';
}

class StripeGateway extends PaymentGateway {
  show(): string {
    // this.apiKey       // error: private
    return this.currency; // ok: protected
  }
}

const gateway = new StripeGateway();
gateway.name; // ok
// gateway.currency; // error: protected
```

**In NestJS:**

| Use | For |
|---|---|
| `public` | Methods that a controller calls |
| `private` | Helper methods and injected services |
| `protected` | Things a base class shares with its children |

**Remember:** `private` is only checked by TypeScript. For real privacy at runtime, use `#apiKey`.

[⬆ Topics](#topics)

---

## 4. Getters and Setters

**What:** a method that you use like a normal field.

- **Getter:** calculates or returns a value.
- **Setter:** checks a value before saving it.

```ts
class Order {
  private _discount = 0;

  constructor(private readonly price: number) {}

  get total(): number {
    return this.price - this._discount;
  }

  set discount(value: number) {
    if (value < 0 || value > this.price) {
      throw new Error('Invalid discount');
    }
    this._discount = value;
  }
}

const order = new Order(1000);
order.discount = 200; // runs the setter
order.total;          // 800, no () needed
```

**In NestJS:** a calculated field on an entity.

```ts
export class UserEntity {
  firstName: string;
  lastName: string;

  @Expose() // from class-transformer
  get fullName(): string {
    return `${this.firstName} ${this.lastName}`;
  }
}
```

`@Expose()` adds the getter to the response when you use `ClassSerializerInterceptor`.

[⬆ Topics](#topics)

---

## 5. Encapsulation

**What:** keep the data private and change it only through safe methods.

**Problem:** anyone can break the data.

```ts
class BadWallet {
  balance = 100;
}

const badWallet = new BadWallet();
badWallet.balance = -5000; // nothing stops this
```

**Solution:** hide the balance and put the rules in methods.

```ts
class Wallet {
  private balance = 0;

  deposit(amount: number): void {
    if (amount <= 0) throw new Error('Invalid amount');
    this.balance += amount;
  }

  withdraw(amount: number): void {
    if (amount <= 0) throw new Error('Invalid amount');
    if (amount > this.balance) throw new Error('Not enough balance');
    this.balance -= amount;
  }

  getBalance(): number {
    return this.balance;
  }
}
```

**In NestJS:** a service does the same job. The controller calls `walletService.withdraw()` and never touches the repository directly, so the rules are always applied.

[⬆ Topics](#topics)

---

## 6. Inheritance (extends)

**What:** a child class gets the fields and methods of its parent. Write common code once.

```ts
class BaseGateway {
  protected log(message: string): void {
    console.log(`[Payment] ${message}`);
  }
}

class StripeGateway extends BaseGateway {
  pay(amount: number): void {
    this.log(`Stripe paid ${amount}`); // from the parent
  }
}

class RazorpayGateway extends BaseGateway {
  pay(amount: number): void {
    this.log(`Razorpay paid ${amount}`);
  }
}
```

**In NestJS:** common entity fields, and your own exceptions.

```ts
export abstract class BaseEntity {
  id: number;
  createdAt: Date;
  updatedAt: Date;
}

export class PaymentEntity extends BaseEntity {
  amount: number;
}

export class PaymentFailedException extends BadRequestException {
  constructor(reason: string) {
    super(`Payment failed: ${reason}`);
  }
}
```

**Remember:**
- A class can extend only **one** class.
- Use it only for an "is a" relation: Stripe **is a** gateway. If a class just needs to **use** another one, inject it.

[⬆ Topics](#topics)

---

## 7. super and override

- **`super()`** calls the parent's constructor.
- **`super.method()`** calls the parent's method.
- **`override`** replaces a parent's method.

```ts
class BaseGateway {
  constructor(protected readonly name: string) {}

  getFee(amount: number): number {
    return amount * 0.02;
  }
}

class StripeGateway extends BaseGateway {
  constructor() {
    super('stripe'); // must come before using this
  }

  override getFee(amount: number): number {
    return super.getFee(amount) + 3; // parent fee + 3 extra
  }
}

new StripeGateway().getFee(100); // 5
```

**In NestJS:** extend the JWT guard to allow public routes.

```ts
@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {
  constructor(private readonly reflector: Reflector) {
    super();
  }

  override canActivate(context: ExecutionContext) {
    const isPublic = this.reflector.get<boolean>('isPublic', context.getHandler());
    return isPublic ? true : super.canActivate(context);
  }
}
```

**Tip:** always write `override`. If you mistype the method name, TypeScript tells you.

[⬆ Topics](#topics)

---

## 8. Abstraction (abstract class)

**What:** show **what** to do, hide **how** it is done.

An abstract class:
- cannot be created with `new`
- can have ready code (shared by all children)
- can have `abstract` methods (each child must write its own)

```ts
abstract class PaymentGateway {
  // every child must write this
  abstract charge(amount: number): Promise<string>;

  // shared by every child
  async pay(amount: number): Promise<string> {
    if (amount <= 0) throw new Error('Invalid amount');
    return this.charge(amount);
  }
}

class StripeGateway extends PaymentGateway {
  async charge(amount: number): Promise<string> {
    return `stripe_${amount}`; // the real Stripe API call goes here
  }
}

// new PaymentGateway(); // error: abstract
new StripeGateway().pay(500);
```

The amount check is written once, and every gateway gets it.

**In NestJS - payment system:** the service only knows `PaymentGateway`. It does not know about Stripe.

```ts
@Injectable()
export class CheckoutService {
  constructor(private readonly gateway: PaymentGateway) {}

  checkout(amount: number): Promise<string> {
    return this.gateway.pay(amount);
  }
}

@Module({
  providers: [
    CheckoutService,
    { provide: PaymentGateway, useClass: StripeGateway }, // change only this line
  ],
})
export class PaymentModule {}
```

**In NestJS - repository pattern:** the same idea for the database.

```ts
export abstract class UserRepository {
  abstract findById(id: number): Promise<{ id: number } | null>;
}

// TypeOrmUserRepository extends UserRepository  → real database
// InMemoryUserRepository extends UserRepository → tests
```

Your service stays the same when the database changes.

[⬆ Topics](#topics)

---

## 9. Interfaces in OOP (implements)

**What:** a contract with no code. A class that `implements` it must have everything in it.

```ts
interface Refundable {
  refund(paymentId: string): Promise<void>;
}

interface Trackable {
  getStatus(paymentId: string): Promise<string>;
}

// a class can implement many interfaces
class StripeGateway implements Refundable, Trackable {
  async refund(paymentId: string): Promise<void> {}

  async getStatus(paymentId: string): Promise<string> {
    return 'paid';
  }
}

// cash cannot be tracked, so it implements only one
class CashGateway implements Refundable {
  async refund(paymentId: string): Promise<void> {}
}
```

**In NestJS:** you use these built-in interfaces all the time.

| Interface | Method you must write |
|---|---|
| `CanActivate` | `canActivate()` for guards |
| `NestInterceptor` | `intercept()` |
| `PipeTransform` | `transform()` |
| `ExceptionFilter` | `catch()` |
| `OnModuleInit` | `onModuleInit()` |

```ts
@Injectable()
export class ApiKeyGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    return request.headers['x-api-key'] === process.env.API_KEY;
  }
}
```

[⬆ Topics](#topics)

---

## 10. extends vs implements

| | `extends` | `implements` |
|---|---|---|
| Meaning | Get the parent's code | Promise to follow a contract |
| Gives you code? | Yes | No, you write everything |
| How many? | Only one class | Many interfaces |
| Example | `StripeGateway extends PaymentGateway` | `AuthGuard implements CanActivate` |

**Both together:**

```ts
abstract class PaymentGateway {
  abstract charge(amount: number): Promise<string>;
}

interface Refundable {
  refund(paymentId: string): Promise<void>;
}

class StripeGateway extends PaymentGateway implements Refundable {
  async charge(amount: number): Promise<string> {
    return `stripe_${amount}`;
  }

  async refund(paymentId: string): Promise<void> {}
}
```

[⬆ Topics](#topics)

---

## 11. Abstract Class vs Interface

| | Abstract class | Interface |
|---|---|---|
| Can have ready code | Yes | No |
| Exists at runtime | Yes | No |
| Can be injected by its type in NestJS | Yes | No, needs a token |
| How many per class | One | Many |

**Why does this matter in NestJS?** An interface is gone at runtime, so NestJS has nothing to look for.

```ts
interface SmsSender {
  send(text: string): void;
}

// With an interface: you need a token
export const SMS_SENDER = Symbol('SMS_SENDER');

@Injectable()
export class OtpService {
  constructor(@Inject(SMS_SENDER) private readonly sms: SmsSender) {}
}

// With an abstract class: no token needed
export abstract class EmailSender {
  abstract send(text: string): void;
}

@Injectable()
export class WelcomeService {
  constructor(private readonly email: EmailSender) {}
}
```

In the module:

```ts
const providers = [
  { provide: SMS_SENDER, useClass: TwilioSender },
  { provide: EmailSender, useClass: SendGridSender },
];
```

**Easy rule:**
- Shared code, or you want to inject it easily → **abstract class**
- Only a contract, or a class needs many of them → **interface**

[⬆ Topics](#topics)

---

## 12. Polymorphism

**What:** same method name, different behaviour for each class.

**Problem:** a long `if / else` that grows with every new gateway.

```ts
function payBad(method: string, amount: number): string {
  if (method === 'stripe') return `stripe_${amount}`;
  else if (method === 'razorpay') return `razorpay_${amount}`;
  else throw new Error('Unknown method');
}
```

**Solution:** every class has its own `pay()`.

```ts
abstract class PaymentGateway {
  abstract pay(amount: number): string;
}

class StripeGateway extends PaymentGateway {
  pay(amount: number): string {
    return `stripe_${amount}`;
  }
}

class RazorpayGateway extends PaymentGateway {
  pay(amount: number): string {
    return `razorpay_${amount}`;
  }
}

function checkout(gateway: PaymentGateway, amount: number): string {
  return gateway.pay(amount); // works for any gateway
}

checkout(new StripeGateway(), 500);   // 'stripe_500'
checkout(new RazorpayGateway(), 500); // 'razorpay_500'
```

To add PayPal, you add one new class. `checkout` does not change.

**In NestJS:** payment gateways, notifications (email, SMS, push) and file storage (local, S3). Choosing a class at runtime like this is called the **strategy pattern**. See the full example in section 14.

[⬆ Topics](#topics)

---

## 13. Static

**What:** belongs to the class, not to an object. No `new` needed.

```ts
class MoneyUtil {
  static readonly CURRENCY = 'INR';

  static toPaise(rupees: number): number {
    return Math.round(rupees * 100);
  }
}

MoneyUtil.toPaise(99.5); // 9950
MoneyUtil.CURRENCY;      // 'INR'
```

**In NestJS:** `forRoot()` is a static method. It lets you pass settings to a module.

```ts
@Module({})
export class PaymentModule {
  static forRoot(apiKey: string): DynamicModule {
    return {
      module: PaymentModule,
      providers: [{ provide: 'PAYMENT_API_KEY', useValue: apiKey }],
      exports: ['PAYMENT_API_KEY'],
    };
  }
}

// imports: [PaymentModule.forRoot('my-key')]
```

**Remember:**
- A static method cannot use injected services, because there is no object.
- Use it for small helpers. Keep business logic in a service.

[⬆ Topics](#topics)

---

## 14. Full Example: Payment System

The user picks a payment method, and the right gateway runs. This uses almost every topic above.

```ts
type PaymentMethod = 'stripe' | 'razorpay';

// Abstraction: what every gateway must do
export abstract class PaymentGateway {
  abstract readonly method: PaymentMethod;
  protected abstract charge(amount: number): Promise<string>;

  // Shared code: written once
  async pay(amount: number): Promise<string> {
    if (amount <= 0) {
      throw new BadRequestException('Invalid amount');
    }
    return this.charge(amount);
  }
}

// Inheritance: each gateway writes only its own part
@Injectable()
export class StripeGateway extends PaymentGateway {
  readonly method = 'stripe';

  protected async charge(amount: number): Promise<string> {
    return `stripe_${amount}`; // call the Stripe API here
  }
}

@Injectable()
export class RazorpayGateway extends PaymentGateway {
  readonly method = 'razorpay';

  protected async charge(amount: number): Promise<string> {
    return `razorpay_${amount}`; // call the Razorpay API here
  }
}

// Encapsulation: the list of gateways is private
@Injectable()
export class PaymentService {
  private readonly gateways: PaymentGateway[];

  constructor(stripe: StripeGateway, razorpay: RazorpayGateway) {
    this.gateways = [stripe, razorpay];
  }

  async pay(method: PaymentMethod, amount: number): Promise<string> {
    const gateway = this.gateways.find((g) => g.method === method);

    if (!gateway) {
      throw new BadRequestException('Payment method not supported');
    }

    return gateway.pay(amount); // Polymorphism
  }
}

@Module({
  providers: [StripeGateway, RazorpayGateway, PaymentService],
  exports: [PaymentService],
})
export class PaymentModule {}
```

**To add PayPal:**
1. Add `'paypal'` to `PaymentMethod`.
2. Create `PaypalGateway extends PaymentGateway`.
3. Add it to the module and to the `PaymentService` constructor.

The payment logic in `pay()` does not change.

[⬆ Topics](#topics)

---

## 15. Most Used Combinations

Which one can go with which, starting with the most used in NestJS.

| # | Combination | Keyword | Where you see it in NestJS |
|---|---|---|---|
| 1 | Class → interface | `implements` | `CanActivate`, `OnModuleInit`, `PipeTransform`, `NestInterceptor`, `NestMiddleware`, `ExceptionFilter` |
| 2 | Class → normal class | `extends` | Custom exceptions, `PartialType(CreateUserDto)`, `PassportStrategy(Strategy)` |
| 3 | Class → abstract class | `extends` | `StripeGateway extends PaymentGateway`, base repositories |
| 4 | Interface → interface | `extends` | `Admin extends User` |
| 5 | Class → class + interface | `extends` + `implements` | A gateway that can also refund |

```ts
// 1. Class → interface: follow a contract
@Injectable()
export class CacheService implements OnModuleInit {
  onModuleInit(): void {
    console.log('cache ready');
  }
}

// 2. Class → normal class: reuse ready code
export class OrderNotFoundException extends NotFoundException {
  constructor(id: number) {
    super(`Order ${id} not found`);
  }
}

// 3. Class → abstract class: reuse code and fill in the missing part
export abstract class PaymentGateway {
  abstract pay(amount: number): string;
}

@Injectable()
export class StripeGateway extends PaymentGateway {
  pay(amount: number): string {
    return `stripe_${amount}`;
  }
}

// 4. Interface → interface: build a bigger type from a smaller one
interface User {
  id: number;
}

interface Admin extends User {
  role: string;
}

// 5. Both: extends comes first, then implements
interface Refundable {
  refund(id: string): void;
}

@Injectable()
export class RazorpayGateway extends PaymentGateway implements Refundable {
  pay(amount: number): string {
    return `razorpay_${amount}`;
  }

  refund(id: string): void {}
}
```

**Easy way to remember:**
- Same kind (class → class, interface → interface) → `extends`
- Class → interface → `implements`
- An interface can never `implements` anything, because it has no code.

[⬆ Topics](#topics)

---

## 16. Quick Revision

| Topic | One line | NestJS use |
|---|---|---|
| Class / object | Blueprint / real thing | Services, controllers, DTOs |
| Constructor | Runs when created | Dependency injection |
| `private` | Only this class | Injected services, helpers |
| `protected` | This class and its children | Base classes |
| Getter / setter | Method used like a field | `fullName`, `total` |
| Encapsulation | Hide data, use safe methods | Rules live in the service |
| Inheritance | Reuse the parent's code | Custom exceptions, base entity |
| `super` / `override` | Call / replace the parent | `JwtAuthGuard` |
| Abstraction | What, not how | `PaymentGateway`, repository |
| Interface | Contract with no code | `CanActivate`, `OnModuleInit` |
| Polymorphism | Same method, different behaviour | Swap payment gateways |
| Static | Belongs to the class | `forRoot()`, helpers |

**The four pillars of OOP:**

| Pillar | Remember it as |
|---|---|
| Encapsulation | Protect the data |
| Abstraction | Hide the details |
| Inheritance | Reuse the code |
| Polymorphism | One method, many forms |

[⬆ Topics](#topics)

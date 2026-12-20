# NestJS Dependency Injection

## Topics

1. [What is Dependency Injection](#1-what-is-dependency-injection)
2. [IoC Container](#2-ioc-container)
3. [How NestJS Injects a Provider](#3-how-nestjs-injects-a-provider)
4. [Types of Providers](#4-types-of-providers)
5. [useClass](#5-useclass)
6. [useValue](#6-usevalue)
7. [useFactory](#7-usefactory)
8. [useExisting](#8-useexisting)
9. [Injection Tokens and @Inject()](#9-injection-tokens-and-inject)
10. [Error: Can't Resolve Dependencies](#10-error-cant-resolve-dependencies)
11. [Interview Questions](#11-interview-questions)

---

## 1. What is Dependency Injection

**What:** a class does not create the things it needs. It **receives** them from outside.

**Problem:** the class creates its own dependency.

```ts
class BadOrderService {
  private paymentService = new PaymentService(); // fixed forever
}
```

- You cannot swap it for a fake one in tests.
- If the `PaymentService` constructor changes, you must fix every place that creates it.

**Solution:** ask for it in the constructor.

```ts
@Injectable()
export class OrderService {
  constructor(private readonly paymentService: PaymentService) {}

  checkout(amount: number): string {
    return this.paymentService.pay(amount);
  }
}
```

**In a test,** you can pass a fake one:

```ts
const fakePayment = { pay: () => 'fake-payment' } as unknown as PaymentService;
const service = new OrderService(fakePayment);
```

**Benefits:** easy to test, easy to swap, and less repeated code.

[⬆ Topics](#topics)

---

## 2. IoC Container

**IoC (Inversion of Control):** you give up the control of creating objects. The framework does it for you.

| Term | Meaning |
|---|---|
| IoC | The idea: the framework creates and manages objects |
| DI | How it is done: objects are passed into the constructor |
| IoC container | The place in NestJS that creates and stores the objects |

**Think of a restaurant:** you don't cook. You order, and the kitchen brings the food. The kitchen is the container.

[⬆ Topics](#topics)

---

## 3. How NestJS Injects a Provider

Three steps are needed:

```ts
// 1. Mark the class
@Injectable()
export class PaymentService {}

// 2. Ask for it
@Injectable()
export class OrderService {
  constructor(private readonly paymentService: PaymentService) {}
}

// 3. Register both
@Module({
  providers: [PaymentService, OrderService],
})
export class OrderModule {}
```

**What NestJS does at startup:**
1. It sees that `OrderService` needs `PaymentService`.
2. It creates `PaymentService` first, or reuses it if it already exists.
3. It creates `OrderService` and passes `PaymentService` in.
4. It keeps both and shares the same copy everywhere.

**Where does it know the type from?** TypeScript saves the constructor types when compiling (`emitDecoratorMetadata`). This is why a class works as a type to inject, but an interface does not.

[⬆ Topics](#topics)

---

## 4. Types of Providers

`providers: [PaymentService]` is a short form of:

```ts
const provider = {
  provide: PaymentService,  // the token: what others ask for
  useClass: PaymentService, // what they get
};
```

| Type | Gives | Use it when |
|---|---|---|
| `useClass` | An object of a class | You want to swap the class |
| `useValue` | A ready value | Constants, or fakes in tests |
| `useFactory` | The result of a function | It needs other services, or async setup |
| `useExisting` | Another provider that exists | You want a second name for it |

[⬆ Topics](#topics)

---

## 5. useClass

**What:** "when someone asks for X, create class Y".

```ts
export abstract class PaymentGateway {
  abstract pay(amount: number): string;
}

@Injectable()
export class StripeGateway extends PaymentGateway {
  pay(amount: number): string {
    return `stripe_${amount}`;
  }
}

@Injectable()
export class FakeGateway extends PaymentGateway {
  pay(amount: number): string {
    return `fake_${amount}`;
  }
}

@Module({
  providers: [
    {
      provide: PaymentGateway,
      useClass: process.env.NODE_ENV === 'production' ? StripeGateway : FakeGateway,
    },
  ],
  exports: [PaymentGateway],
})
export class PaymentModule {}
```

Every service asks for `PaymentGateway`. Nobody needs to know which one is used.

[⬆ Topics](#topics)

---

## 6. useValue

**What:** give a ready value. NestJS does not create anything.

```ts
@Module({
  providers: [{ provide: 'TAX_RATE', useValue: 0.18 }],
  exports: ['TAX_RATE'],
})
export class TaxModule {}

@Injectable()
export class InvoiceService {
  constructor(@Inject('TAX_RATE') private readonly taxRate: number) {}

  getTotal(price: number): number {
    return price + price * this.taxRate;
  }
}
```

**Most common use:** a fake service in a test.

```ts
const moduleRef = await Test.createTestingModule({
  providers: [
    OrderService,
    { provide: PaymentService, useValue: { pay: () => 'fake-payment' } },
  ],
}).compile();

const orderService = moduleRef.get(OrderService);
```

[⬆ Topics](#topics)

---

## 7. useFactory

**What:** a function creates the provider. It can use other providers and it can be `async`.

```ts
export const REDIS_CLIENT = Symbol('REDIS_CLIENT');

@Module({
  providers: [
    {
      provide: REDIS_CLIENT,
      inject: [ConfigService], // passed to the function in this order
      useFactory: async (config: ConfigService) => {
        const client = createClient({ url: config.getOrThrow<string>('REDIS_URL') });
        await client.connect();
        return client;
      },
    },
  ],
  exports: [REDIS_CLIENT],
})
export class RedisModule {}
```

NestJS waits for the Promise before it starts the app. So the connection is ready when the first request comes.

**Common mistake:** forgetting `inject`. Then `config` is `undefined`.

[⬆ Topics](#topics)

---

## 8. useExisting

**What:** a second name for a provider that already exists. Both names give the **same object**.

```ts
@Injectable()
export class LoggerService {}

@Module({
  providers: [
    LoggerService,
    { provide: 'APP_LOGGER', useExisting: LoggerService },
  ],
})
export class LoggerModule {}
```

**`useExisting` vs `useClass`:**
- `useExisting` → the same object, reused.
- `useClass` → a new, second object.

[⬆ Topics](#topics)

---

## 9. Injection Tokens and @Inject()

**What:** a token is the name NestJS uses to find a provider.

| Token | Example | Need `@Inject()`? |
|---|---|---|
| Class | `PaymentService` | No |
| Abstract class | `PaymentGateway` | No |
| String | `'TAX_RATE'` | Yes |
| Symbol | `REDIS_CLIENT` | Yes |

**An interface needs a token,** because it is gone at runtime:

```ts
export interface SmsSender {
  send(phone: string, text: string): void;
}

export const SMS_SENDER = Symbol('SMS_SENDER');

@Injectable()
export class OtpService {
  constructor(@Inject(SMS_SENDER) private readonly sms: SmsSender) {}

  sendOtp(phone: string): void {
    this.sms.send(phone, 'Your OTP is 1234');
  }
}
```

**Tip:** use a `Symbol` or a constant, not a plain string. Two strings can be the same by accident.

**Optional dependency:** use `@Optional()`. You get `undefined` if it is not registered.

```ts
@Injectable()
export class AuditService {
  constructor(@Optional() @Inject('AUDIT_URL') private readonly url?: string) {}
}
```

[⬆ Topics](#topics)

---

## 10. Error: Can't Resolve Dependencies

```
Nest can't resolve dependencies of the OrderService (?).
Please make sure that the argument PaymentService at index [0]
is available in the OrderModule module.
```

**How to read it:** `OrderService` needs `PaymentService` (the `?`), but `OrderModule` cannot see it.

| Check | Fix |
|---|---|
| Is it in `providers` of its own module? | Add it |
| Does it live in another module? | Add it to `exports` there, and import that module |
| Are you injecting an interface? | Use a token with `@Inject()` |
| Do two classes need each other? | Use `forwardRef`, or split the code |
| Did you use `import type` for the class? | Use a normal `import` |

**Most common reason:** `exports` was forgotten.

[⬆ Topics](#topics)

---

## 11. Interview Questions

**1. What is dependency injection?**
A pattern where a class receives its dependencies from outside instead of creating them. This makes code easy to test and change.

**2. What is the difference between IoC and DI?**
IoC is the idea that the framework controls the creation of objects. DI is one way to do it, by passing them into the constructor.

**3. How does NestJS know what to inject?**
TypeScript saves the constructor types as metadata. NestJS uses each type as a token and looks it up in its container.

**4. What are custom providers?**
Providers where you decide what is injected, using `useClass`, `useValue`, `useFactory` or `useExisting`.

**5. When do you use `useFactory`?**
When creating the provider needs other services or async work, such as opening a database or Redis connection.

**6. What is the difference between `useClass` and `useExisting`?**
`useClass` creates a new object. `useExisting` gives the same object under another name.

**7. Why can't you inject an interface directly?**
Interfaces don't exist at runtime, so there is nothing to use as a token. Use a symbol with `@Inject()`, or an abstract class.

**8. What is an injection token?**
The unique key used to find a provider. It can be a class, a string or a symbol.

**9. How do you fix "Nest can't resolve dependencies"?**
Check that the provider is registered, exported from its module, and that its module is imported. Then check for circular dependencies.

**10. How does DI help in testing?**
You can replace a real service with a fake one, using `useValue` or `overrideProvider`, without changing the class.

[⬆ Topics](#topics)

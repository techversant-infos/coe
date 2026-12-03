# ColdFusion Best Practices: The Ultimate Survival Guide  

**Status:** Active · **Owner:** CoE Team · **Last updated:** 2026-12-03 · **Next review:** 2027-06-03

**Version:** 1.1  
**Issued by:** Techversant Center of Excellence (CoE)  
**Effective Date:** November 2025  
**Contributors:** Nandu S, Aswathy S, Deepak Jose, Lajin M J  

*How to write ColdFusion code that doesn’t make you want to scream into a pillow.*

## 📚 Table of Contents

- [Intro: Why Bother?](#-intro-why-bother)
- [Application.cfc: Your App’s Control Panel](#-applicationcfc-your-apps-control-panel)
- [Scopes: Where Stuff Lives](#️-scopes-where-stuff-lives)
- [Security: Lock the Doors](#️-security-lock-the-doors)
- [Database Queries: Don’t Be That Person](#-database-queries-dont-be-that-person)
- [Performance: Need for Speed](#-performance-need-for-speed)
- [Modularization & DI: Lego Mastery](#-modularization--dependency-injection)
- [Error Handling: Expect Chaos](#-error-handling-expect-chaos)
- [Logging: Your App’s Diary](#-logging-your-apps-diary)
- [Debugging: Becoming a Code Detective](#-debugging-becoming-a-code-detective)
- [Documentation & Comments](#-documentation--comments)
- [Testing](#-testing)
- [Environment Management](#-environment-management)
- [Starting a New Project](#️-starting-a-new-project)
- [Joining an Existing Project](#-joining-an-existing-project)
- [Deployment & CI/CD](#-deployment--cicd)
- [Quick Wins](#-quick-wins)
- [Conclusion: Be the Hero](#-conclusion-be-the-hero)

## 🎬 Intro: Why Bother?

Writing good ColdFusion is like following a recipe — skip steps and you’ll end up with chaos instead of code.  
> “Good code is its own best documentation.”  
> — *Some Smart Developer Who Got Tired of Fixing Bad Code*

Good CFML isn’t about being clever; it’s about being **clear, consistent, and maintainable**.  
Future-you (and your teammates) will thank you.

## 🧠 Application.cfc: Your App’s Control Panel

This file is your app’s **cockpit** — mess it up, and you’re flying blind.

```coldfusion
component {
  // 1. Basic settings
  this.name = "MyApp_#hash(getCurrentTemplatePath())#";
  this.sessionManagement = true;
  this.clientManagement = false;

  // 2. App startup (pre-flight): load settings and create shared services once.
  // A component can define onApplicationStart() only once.
  function onApplicationStart() {
    application.config = new models.ConfigService().load();
    application.services = {
      userService = new models.UserService(),
      logger = new models.Logger()
    };
    return true;
  }

  // 3. Request security: refuse debug requests outside local development
  function onRequestStart(string targetPage) {
    if (url.keyExists("debug") && application.config.environment != "local") {
      throw(type="Security.DebugDisabled", message="Debug mode is disabled outside local development");
    }
    return true;
  }
}
```

💡 *Use `onMissingTemplate()` to make your 404s user-friendly instead of “File not found!”*

## 🗺️ Scopes: Where Stuff Lives

Scopes are like rooms in your house — put things where they belong.

| Scope | Lifespan | Analogy | Use For |
|-------|-----------|----------|----------|
| `variables` | page request, or the CFC instance | junk drawer | private values in a page or component |
| `arguments` | function call | grocery list | parameters |
| `local` | function execution | post-it notes | scoped variables |
| `this` | CFC instance | ID card | public properties/methods |
| `session` | user session | backpack | user data |
| `application` | app lifetime | fridge | shared data |
| `request` | one request | takeout menu | temp data passing |
| `server` | server lifetime | foundation | rarely used |
| `cookie` | browser | loyalty card | preferences |
| `cgi` | request info | passport | headers/env vars |

🚨 **DON’T:**  

```coldfusion
application.tempData = "why is this here?";
```

✅ **DO:**  

```coldfusion
cflock(type="exclusive", scope="application") {
  application.cache = {};
}
```

## 🛡️ Security: Lock the Doors

Security is like brushing your teeth — skip it, and things get painful fast.

```cfscript
// Password hashing: never use hash() with SHA-512 or any other fast hash, because stolen
// hashes are cheap to crack. Use a slow, salted password hash such as bcrypt or Argon2id.
// This example uses the BCrypt module from ForgeBox, injected as variables.bcrypt.
function setPassword(required string password) {
  variables.passwordHash = bcrypt.hashPassword(arguments.password);
}

// Validate uploads: also check the MIME type and size, and store files outside the web root
if (!arrayContains(["jpg","pdf","png"], fileExt)) {
  throw("Invalid file type");
}
```

### Security Checklist:

✅ Use `<cfqueryparam>` in **every** query  
✅ Hash passwords with bcrypt or Argon2id, never with `hash()`  
✅ Block direct CFC access via `onRequestStart()`  
✅ Escape output with `encodeForHTML()` / `encodeForJavaScript()`

## 💾 Database Queries: Don’t Be That Person

Bad queries are like leaving your car running — wasteful and dangerous.

❌ **Never Do This**

```coldfusion
queryExecute("SELECT * FROM users WHERE id = #url.id#");
```

✅ **Do This**

```coldfusion
queryExecute(
  "SELECT * FROM users WHERE id = :id",
  { id: { value: url.id, cfsqltype: "cf_sql_integer" } }
);
```

💡 **Join Instead of Loop**

```coldfusion
queryExecute("
  SELECT u.*, o.order_date
  FROM users u
  LEFT JOIN orders o ON u.id = o.user_id
  WHERE u.id IN (:ids)
", { ids: { value: userIDs, cfsqltype: "cf_sql_integer", list: true } });
```

## ⚡ Performance: Need for Speed

Slow apps are like elevators that stop at every floor.

```coldfusion
productList = cacheGet("products");
if (isNull(productList)) {
  productList = productService.list();
  cachePut("products", productList, createTimeSpan(1,0,0,0));
}
```

### Top Tips:

- Cache expensive queries
- Avoid `session` bloat
- Use `cachedWithin` wisely
- Benchmark regularly

## 🧩 Modularization & Dependency Injection

### ❌ Don’t Write God Objects

```coldfusion
component {
  function processOrder() { /* 300 lines */ }
  function sendEmail() { /* 200 lines */ }
}
```

### ✅ Do This

```
/services/
  OrderService.cfc
  EmailService.cfc
  Logger.cfc
```

### Dependency Injection

```coldfusion
component accessors="true" {
  property name="userService" inject="UserService";
  property name="logger" inject="Logger";

  function getUser(id) {
    return userService.getUserById(id);
  }
}


```

💡 *Use WireBox or DI/1 for larger apps.*

## 🚨 Error Handling: Expect Chaos

```coldfusion
try {
  payment = paymentService.process(form.amount);
} catch (PaymentFailed e) {
  logService.error(e);
  throw(type="Payment.Error", message="Payment failed. Try another card?");
} catch (any e) {
  logService.error(e);
  rethrow;
}
```

🔴 Don’t:

- Use empty catch blocks  
- Hide stack traces  
- Expose raw error messages

## 📓 Logging: Your App’s Diary

```coldfusion
cflog(
  text = "Payment failed for user #userID#, order #orderID#. Error: #e.message#",
  file = "payment",
  type = "error"
);
```

✅ **Good Logs Include:**  

- Who (User/Session ID)  
- What (Error context)  
- When (Timestamps)  
- Where (Page or module)  

🚫 **Never log** passwords, card numbers, tokens or a whole `form` scope.

## 🔍 Debugging: Becoming a Code Detective

```coldfusion
writeDump(var=local, label="LOCAL SCOPE", abort=true); // local machine only, never in committed code
```

**Pro Tips:**

- Add checkpoints (`writeOutput("Reached X")`)
- Check logs first
- Use CF Builder or VS Code debugger
- Suspect the code you “didn’t touch”

## 📝 Documentation & Comments

```coldfusion
/**
 * Calculates discount for a user
 * @userID numeric - The user’s ID
 * @orderTotal numeric - The total
 * @return numeric - Discount percent
 */
function calculateDiscount(required numeric userID, required numeric orderTotal) {
  if (userService.isPremium(userID) && orderTotal >= 100) {
    return 10;
  }
  return 0;
}
```

## 🧪 Testing

```coldfusion
component extends="testbox.system.BaseSpec" {
  function run() {
    describe("UserService", function() {
      it("should validate emails", function() {
        expect(service.isValidEmail("test@example.com")).toBeTrue();
      });
    });
  }
}
```

**Testing Pyramid**

- 70% Unit  
- 20% Integration  
- 10% UI  

## 🌿 Environment Management

Settings that change between environments come from environment variables, never from code. Keep local values in
a `.env` file that is listed in `.gitignore`, and commit a `.env.example`. ColdBox apps read them with
`getSystemSetting()`.

```coldfusion
// Application.cfc: works on Lucee and Adobe ColdFusion
variables.env = createObject("java", "java.lang.System").getenv();
this.datasource = variables.env.get("APP_DATASOURCE") ?: "app_dev";
```

## 🛠️ Starting a New Project

Checklist:

- ✅ Error handling  
- ✅ Security (CSRF, CORS)  
- ✅ Logging setup  
- ✅ DI configuration  
- ✅ Environment detection  
- ✅ Base service layer

## 🔍 Joining an Existing Project

1. Find `Application.cfc`  
2. Review configs  
3. Run tests  
4. Deploy locally  
5. Identify key services  
6. Document what you learn  

## 🚀 Deployment & CI/CD

```yaml
# ----------------------------------------------------------
# Workflow name (appears in GitHub Actions tab)
# ----------------------------------------------------------
name: Deploy

# ----------------------------------------------------------
# Trigger: when this workflow should run
# Tests run on every pull request. A release tag such as v2.4.0
# deploys to production, as the Git Workflow standard requires.
# ----------------------------------------------------------
on:
  pull_request:
  push:
    tags: ["v*"]

# ----------------------------------------------------------
# Jobs define the sequence of tasks to run.
# ----------------------------------------------------------
jobs:
  deploy:                       # Job name
    runs-on: ubuntu-latest      # Use the latest Ubuntu runner provided by GitHub

    steps:                      # Each step runs a command or an action
      # ----------------------------------------------------------
      # Step 1: Check out the repository code
      # This downloads your repository files into the runner
      # so the workflow can access and execute them.
      # ----------------------------------------------------------
      - uses: actions/checkout@v4

      # ----------------------------------------------------------
      # Step 2: Run your test script
      # './run_tests.sh' should exist in your repo and define how to test your code.
      # If this step fails (non-zero exit code), the next step will be skipped.
      # ----------------------------------------------------------
      - run: ./run_tests.sh

      # ----------------------------------------------------------
      # Step 3: Conditional deployment
      # The 'if' condition means:
      #   → Only run this step if all previous steps succeeded AND
      #   → The run was started by a release tag (refs/tags/v...).
      #
      # './deploy_to_prod.sh' is your custom deployment script.
      # It will typically push code to production servers, build artifacts,
      # or trigger deployment pipelines.
      # ----------------------------------------------------------
      - if: success() && startsWith(github.ref, 'refs/tags/v')
        run: ./deploy_to_prod.sh

```

✅ **Checklist**

- Automate deployments  
- Test before deploy  
- Support rollbacks  

## ⚡ Quick Wins

- Add `<cfquery timeout="30">`  
- Set `this.scriptProtect = "all";`  
- Add `/cfscripts/healthcheck.cfm`  
- Cache static data  
- Log request times  

## 🎯 Conclusion: Be the Hero

Good ColdFusion isn’t about being flashy — it’s about:

- **Clarity:** Make sense at 3 AM  
- **Humility:** Assume failure  
- **Empathy:** For your teammates & future self  

> “Always code as if the person who ends up maintaining your code is a violent psychopath who knows where you live.”  
> — *Ancient Developer Proverb (Probably)*  

🚀 Go from **dev** to **legend**. One tag at a time.

## Related Documents

- [ColdFusion Style Guide](./coldfusion-style-guide.md)
- [ColdFusion Code Review Checklist](./coldfusion-code-review-checklist.md)
- [ColdFusion and CFML Back-End Roadmap](../../engineering-academy/01-software-engineering/01-backend/coldfusion/README.md)
- [Security checklist](../../security/audit/security-audit-checklist.md)

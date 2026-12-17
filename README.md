# ShopEase

**CSC 2210 · Object Oriented Programming 2 · Lab 09**

ShopEase is a Windows desktop marketplace built with C#, Windows Forms, and SQL Server LocalDB. The central question in this lab is who can sign in and what each person can do. A customer can shop immediately after registration. A new shop owner must wait for a Super Admin to approve the account.

## Roles and user stories

| Role | What I can do |
| --- | --- |
| Super Admin | Search users, filter by role, approve or suspend accounts, manage categories, and view platform sales. |
| Shop Owner | Add, edit, and remove my own products, check low stock, and review sales over a date range. |
| Customer | Search and filter products, manage my cart, check out across shops, view past orders, export invoices, and review products. |

## Run locally

Use Windows with Visual Studio 2026, the **.NET desktop development** workload, the **.NET Framework 4.8** targeting pack, and SQL Server Express LocalDB.

1. Open `Lab09.slnx` in Visual Studio.
2. Choose **View → SQL Server Object Explorer**. If needed, use **Add SQL Server** to connect to `(localdb)\MSSQLLocalDB` with Windows Authentication.
3. For a fresh installation, right-click that server, select **New Query**, and run the following command once.

   ```sql
   CREATE DATABASE ShopEaseDB;
   ```

4. Refresh **Databases**, right-click **ShopEaseDB**, and select **New Query**. Run each script below in order with **ShopEaseDB** selected. Skip initialization if the database is already populated.

   | Order | Script | Purpose |
   | --- | --- | --- |
   | 1 | `database/Schema.sql` | Create users and shops and insert demo accounts |
   | 2 | `ShopEase/Data/Inventory.sql` | Set up the catalog, inventory, and ordering tables |
   | 3 | `ShopEase/Data/Reviews.sql` | Create the reviews table |

5. Check that `ShopEase/App.config` points to the same server and database. The default connection uses Windows Authentication.

   ```text
   Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=ShopEaseDB;Integrated Security=True
   ```

6. Press **Ctrl+Shift+B** to build, then **Ctrl+F5** to run. Select **Test database connection** on the login screen before signing in.

## Demo accounts

These accounts share the local demonstration password `1234`. The table shows their initial state.

| Username | Role | Expected result |
| --- | --- | --- |
| `admin` | Super Admin | User management dashboard |
| `karim` | Shop Owner | TechZone dashboard |
| `nasrin` | Shop Owner | BookHouse dashboard |
| `rafi`, `sadia` | Customer | Product catalog |
| `tanvir` | Shop Owner | Pending approval |

## Lab 09 walkthrough

1. **Inspect the database.** Open **Tables → dbo.Users → View Data**. Show the username, role, status, and password hash. In **View Designer**, point out the unique username and email constraints and the allowed role and status values.
2. **Register two users.** Try an empty field and a duplicate username or email. Register a customer and a shop owner with different details. Compare their initial statuses.
3. **Test access control.** Try signing in as the pending owner. Sign in as `admin`, search for the owner, filter by role, and approve the account. Verify that the owner can now sign in. Suspend the test account and verify that access is blocked.
4. **Show the three dashboards.** Sign in as `admin`, `karim`, and `rafi` in turn. Log out after each demonstration and check that the login fields are clear.
5. **Show the login safeguards.** Open `UserRepository.cs` and explain how SQL parameters keep input separate from the query. Enter a wrong password three times to disable the Login button. Restart the app to try again.

## How the code fits together

| File under `ShopEase/` | Responsibility |
| --- | --- |
| `Program.cs` | Starts the application with the login form. |
| `Forms/LoginForm.cs` | Handles sign-in, failed attempts, and returning from a dashboard. |
| `Models/User.cs` | Defines the abstract `User` class and its three subclasses. Each overrides `CreateDashboard()` to open the appropriate form. |
| `Utils/Session.cs` | Tracks the signed-in user. |
| `Utils/PasswordHasher.cs` | Converts a password into the hash used by the lab database. |
| `Data/DbHelper.cs` | Provides shared SQL connection and query methods. |
| `Data/UserRepository.cs` | Handles account data and parameterized login queries. |

## Marketplace demo

Sign in as `karim` and add a product. Switch to `rafi`, find it by name, add it to the cart, and check out. Open the order history and export the invoice. Sign back in as `karim` to verify that stock decreased and the sale appears in the report.

The platform report uses a sample 5% commission. Each customer can edit one review per product without a purchase requirement.

> **Classroom use only.** The lab uses SHA-256 password hashes and shared demo credentials. Use fictional data. Before production use, replace the demo accounts and use a salted, adaptive password hashing scheme.

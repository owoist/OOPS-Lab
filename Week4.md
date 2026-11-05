# Code


### File: transaction/Account.java

```java
package transaction;

public class Account {
    private String accountNumber;
    private double balance;

    public Account(String accountNumber, double balance) {
        this.accountNumber = accountNumber;
        this.balance = balance;
    }

    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            System.out.println("Deposited: $" + amount);
        }
    }

    public void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            System.out.println("Withdrew: $" + amount);
        } else {
            System.out.println("Withdrawal failed: Insufficient funds or invalid amount.");
        }
    }

    public String getAccountNumber() { return accountNumber; }
    public double getBalance() { return balance; }
}
```

### File: reports/ReportGenerator.java

```java
package reports;
import transaction.Account;

public class ReportGenerator {
    public static void generateStatement(Account account) {
        System.out.println("\n=== TRANSACTION REPORT ===");
        System.out.println("Account Number : " + account.getAccountNumber());
        System.out.println("Current Balance: $" + account.getBalance());
        System.out.println("==========================\n");
    }
}
```
### File: MainApp.java (Root Directory)

```java
import transaction.Account;
import reports.ReportGenerator;

public class MainApp {
    public static void main(String[] args) {

        Account myAccount = new Account("ACC123456", 1000.0);

        myAccount.deposit(500.0);
        myAccount.withdraw(200.0);

        ReportGenerator.generateStatement(myAccount);

        System.out.println("Mrudhul Manu VS");
    }
}
```

# Output

```
Deposited: $500.0
Withdrew: $200.0

TRANSACTION REPORT:
Account Number : ACC123456
Current Balance: $1300.0
Mrudhul Manu VS
```

# Code 1

```java
import java.util.Scanner;

class SeatAlreadyBookedException extends Exception {
    SeatAlreadyBookedException(String msg) {
        super(msg);
    }
}

class Reservation {
    boolean seats[] = new boolean[5];

    void reserveSeat(int seat) throws SeatAlreadyBookedException {

        if (seat < 1 || seat > 5) {
            throw new ArithmeticException();
        }

        if (seats[seat - 1]) {
            throw new SeatAlreadyBookedException("Seat already booked!");
        }

        seats[seat - 1] = true;
        System.out.println("Ticket booked successfully!");
    }
}

public class RailwayReservation {
    public static void main(String args[]) {

        Scanner sc = new Scanner(System.in);
        Reservation r = new Reservation();
	boolean booked=false; 
        String choice = "yes";

        while (choice.equalsIgnoreCase("yes")) {

            try {
                System.out.print("\nEnter passenger name: ");
                String name = sc.nextLine();

                System.out.println("Passenger: " + name);

                
                while (true) {
                    System.out.print("Enter seat number (1-5): ");
                    int seat = sc.nextInt();

                    try {
                        r.reserveSeat(seat);
			booked=true;
                        break;
                    }
                    catch (SeatAlreadyBookedException e) {
                        System.out.println(e.getMessage());
                        System.out.println("Please choose another seat.");
                    }
                }
            }

            catch (ArithmeticException e) {
                System.out.println("Invalid seat number!");
            }

            catch (java.util.InputMismatchException e) {
                System.out.println("Please enter a valid number!");
            }

            finally {
    		if (booked) {
        		System.out.println("Transaction completed successfully.");
   		 }
    		else {
        System.out.println("Transaction could not be completed.");
   	 }
}

           

            // Validate yes/no choice
            do {
                System.out.print("\nBook another ticket? (yes/no): ");
                choice = sc.nextLine();

                if (!choice.equalsIgnoreCase("yes") &&
                    !choice.equalsIgnoreCase("no")) {

                    System.out.println(
                        "Invalid choice! Please enter yes or no."
                    );
                }

            } while (!choice.equalsIgnoreCase("yes") &&
                     !choice.equalsIgnoreCase("no"));
        }

        System.out.println("\nThank you for using Railway Reservation System!");
        sc.close();
    }
}
```

# Output 1

```
Enter passenger name: Mrudhul
Passenger: Mrudhul
Enter seat number (1-5): 3
Ticket booked successfully!
Transaction completed successfully.

Book another ticket? (yes/no): Invalid choice! Please enter yes or no.

Book another ticket? (yes/no): no

Thank you for using Railway Reservation System!
```

# Code 2

```java
import java.util.Scanner;

class StringOperations {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        String validDomain = "bmsce.ac.in";

        // Accept email address
        System.out.print("Enter student email address: ");
        String email = sc.nextLine();

        // 1. Find length
        System.out.println("Length of email: " + email.length());

        // 2. Extract username
        int pos = email.indexOf('@');
        String username = email.substring(0, pos);
        System.out.println("Username: " + username);

        // 3. Extract and compare domain
        String domain = email.substring(pos + 1);
        System.out.println("Domain: " + domain);

        if (domain.equalsIgnoreCase(validDomain))
            System.out.println("Belongs to BMSCE");
        else
            System.out.println("Does not belong to BMSCE");

        // 4. Convert email to lowercase
        String lowerEmail = email.toLowerCase();
        System.out.println("Lowercase email: " + lowerEmail);

        // 5. Check prefix
        System.out.print("Enter student registration number: ");
        String prefix = sc.nextLine();

        if (email.startsWith(prefix))
            System.out.println("Email starts with the given prefix");
        else
            System.out.println("Email does not start with the given prefix");

        // 6. Check valid domain at the end
        if (email.toLowerCase().endsWith(validDomain))
            System.out.println("Email ends with the valid domain");
        else
            System.out.println("Email does not end with the valid domain");

        // 7. Replace domain
        String newEmail = email.replace(validDomain, "cse.bmsce.ac.in");
        System.out.println("Updated email: " + newEmail);

        // 8. Check whether email contains a sequence
        System.out.print("Enter a character or sequence to search: ");
        String search = sc.nextLine();

        if (email.contains(search))
            System.out.println("Email contains the given sequence");
        else
            System.out.println("Email does not contain the given sequence");

        // 9. Remove leading and trailing spaces
        String trimmedEmail = email.trim();
        System.out.println("Trimmed email: " + trimmedEmail);

        // 10. Compare two email addresses ignoring case
        System.out.print("Enter another email address: ");
        String email2 = sc.nextLine();

        if (email.trim().equalsIgnoreCase(email2.trim()))
            System.out.println("Both email addresses are identical");
        else
            System.out.println("Email addresses are different");

        sc.close();
    }
}
```

# Output 2

```
Enter student email address: mrudhulmanuvs.cs25@bmsce.ac.in
Length of email: 30
Username: mrudhulmanuvs.cs25
Domain: bmsce.ac.in
Belongs to BMSCE
Lowercase email: mrudhulmanuvs.cs25@bmsce.ac.in
```

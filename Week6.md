# Code 1

```java

class BusReservation {
    boolean seatBooked = false;

    void bookSeat(String name) {
        if (!seatBooked) {
            System.out.println(name + " is booking the seat...");
            try {
                Thread.sleep(100);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }

            seatBooked = true;
            System.out.println(name + " successfully booked the seat!");
        } else {
            System.out.println(name + " failed. Seat already booked.");
        }
    }

    synchronized void bookSeatSync(String name) {
        if (!seatBooked) {
            System.out.println(name + " is booking the seat...");
            seatBooked = true;
            System.out.println(name + " successfully booked the seat!");
        } else {
            System.out.println(name + " failed. Seat already booked.");
        }
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {

        BusReservation bus = new BusReservation();

        System.out.println("WITHOUT SYNCHRONIZATION:");

        Thread t1 = new Thread(() -> bus.bookSeat("Alice"));
        Thread t2 = new Thread(() -> bus.bookSeat("Bob"));

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        bus.seatBooked = false;

        System.out.println("\nWITH SYNCHRONIZATION:");

        Thread t3 = new Thread(() -> bus.bookSeatSync("Alice"));
        Thread t4 = new Thread(() -> bus.bookSeatSync("Bob"));

        t3.start();
        t4.start();

        t3.join();
        t4.join();
    }
}
```

# Output 1

```
Bob is booking the seat...
Bob successfully booked the seat!
Mrudhul successfully booked the seat!

WITH SYNCHRONIZATION:
Mrudhul is booking the seat...
Mrudhul successfully booked the seat!
Bob failed. Seat already booked.
```

# Code 2

```java

import java.io.*;

class PatientRecord<T1, T2> {
    T1 pID;
    T2 dAss;

    void addRecord(T1 pID, T2 dAss) {
        this.pID = pID;
        this.dAss = dAss;
    }

    void displayRecord() {
        System.out.println("Patient ID: " + pID);
        System.out.println("Doctor Assigned: " + dAss);
        System.out.println();
    }
}

public class MainRun {
    public static void main(String[] args) throws IOException {

        BufferedReader br = new BufferedReader(
            new InputStreamReader(System.in));

        PatientRecord<String, String> p1 =
            new PatientRecord<>();

        System.out.println("Enter Alphanumeric Patient ID:");
        String id1 = br.readLine();

        System.out.println("Enter Doctor Name:");
        String doctor1 = br.readLine();

        p1.addRecord(id1, doctor1);

        PatientRecord<String, String> p2 =
            new PatientRecord<>();

        System.out.println("Enter Numeric Patient ID:");
        String id2 = br.readLine();

        System.out.println("Enter Doctor Name:");
        String doctor2 = br.readLine();

        p2.addRecord(id2, doctor2);

        System.out.println("\n--- PATIENT RECORDS ---");

        p1.displayRecord();
        p2.displayRecord();
    }
}
```

# Output 2

```
Enter Alphanumeric Patient ID:
123
Enter Doctor Name:
Mrudhul
Enter Numeric Patient ID:
321
Enter Doctor Name:
Luhdurm

--- PATIENT RECORDS ---
Patient ID: 123
Doctor Assigned: Mrudhul

Patient ID: 321
Doctor Assigned: Luhdurm
```

# Map-Assignment
[EmployeeMap.java](https://github.com/user-attachments/files/35532302/EmployeeMap.java)
package com.java.basics;

import java.util.HashMap;
import java.util.Map;

public class EmployeeMap{
    public static void main(String[] args) {
        Map<Integer, String> employees = new HashMap<>();

        employees.put(101, "Arun");
        employees.put(102, "Priya");
        employees.put(103, "Karthik");
        employees.put(104, "Divya");
        employees.put(105, "Meena");

        // Replacing existing key 102's value
        String oldName = employees.put(102, "Priya Sundar");
        System.out.println("Replaced old name for ID 102: " + oldName);

        for (Map.Entry<Integer, String> entry : employees.entrySet()) {
            System.out.println("ID: " + entry.getKey() + " - Name: " + entry.getValue());
        }
    }
}


[CustomerOrderMap.java](https://github.com/user-attachments/files/35532339/CustomerOrderMap.java)
package com.java.basics;

import java.util.LinkedHashMap;
import java.util.Map;

public class CustomerOrderMap{
    public static void main(String[] args) {
        Map<Integer, String> orders = new LinkedHashMap<>();

        orders.put(5001, "Laptop");
        orders.put(5002, "Wireless Mouse");
        orders.put(5003, "Mechanical Keyboard");
        orders.put(5004, "USB-C Hub");
        orders.put(5005, "Monitor Stand");

        // Duplicate key 5002 updates value without changing order position
        orders.put(5002, "Gaming Mouse");

        for (Map.Entry<Integer, String> entry : orders.entrySet()) {
            System.out.println("Order ID: " + entry.getKey() + " - Item: " + entry.getValue());
        }
    }
}


[StudentRollNumberTreeMap.java](https://github.com/user-attachments/files/35532363/StudentRollNumberTreeMap.java)
package com.java.basics;

import java.util.Map;
import java.util.TreeMap;

public class StudentRollNumberTreeMap {
    public static void main(String[] args) {
        Map<Integer, String> students = new TreeMap<>();

        students.put(25, "Karthik");
        students.put(12, "Arun");
        students.put(40, "Meena");
        students.put(18, "Priya");
        students.put(31, "Divya");

        for (Map.Entry<Integer, String> entry : students.entrySet()) {
            System.out.println("Roll No: " + entry.getKey() + " - Name: " + entry.getValue());
        }
    }
}






# Week-3
Add product to cart
import java.util.*;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        ArrayList<Product> products = new ArrayList<>();
        ArrayList<Product> cart = new ArrayList<>();

        products.add(new Product(1, "Laptop", 55000));
        products.add(new Product(2, "Mobile", 25000));
        products.add(new Product(3, "Headphones", 2000));

        System.out.println("===== PRODUCTS =====");

        for (Product p : products) {
            p.display();
        }

        System.out.print("\nEnter product ID to add: ");
        int id = sc.nextInt();

        boolean found = false;

        for (Product p : products) {

            if (p.id == id) {
                cart.add(p);
                System.out.println(p.name + " added to cart!");
                found = true;
                break;
            }
        }

        if (!found) {
            System.out.println("Product not found.");
        }

        System.out.println("\n===== CART =====");

        for (Product p : cart) {
            p.display();
        }

        sc.close();
    }
}

class Product {

    int id;
    String name;
    double price;

    Product(int id, String name, double price) {
        this.id = id;
        this.name = name;
        this.price = price;
    }

    void display() {
        System.out.println(
            id + ". " + name + " - Rs." + price
        );
    }
}

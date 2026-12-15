# Vehicle.java
public abstract class Vehicle {
    protected String plate, owner;

    public Vehicle(String plate, String owner) {
        this.plate = plate;
        this.owner = owner;
    }

    public abstract String getBrand();
    public abstract String getExtra();

    public String toString() {
        return getBrand() + "," + plate + "," + owner + "," + getExtra();
    }
}

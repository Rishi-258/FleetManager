How the Code Demonstrates OOP Concepts

Inheritance
The abstract class Vehicle defines common properties (id, model, maxSpeed, mileage) and abstract methods (move, calculateFuelEfficiency, estimateJourneyTime).
Specialized abstract subclasses (LandVehicle, AirVehicle, WaterVehicle) extend Vehicle and add domain-specific attributes (e.g., numWheels, maxAltitude, hasSail).
Concrete classes like Car, Truck, Bus, Airplane, and CargoShip inherit these features, eliminating code duplication and allowing shared behavior across all vehicles.

Abstract Classes
Vehicle itself is abstract and cannot be instantiated. It forces every subclass to provide concrete implementations for methods such as move and calculateFuelEfficiency, ensuring that each vehicle type specifies how it operates.

Interfaces
Interfaces such as FuelConsumable, CargoCarrier, PassengerCarrier, and Maintainable define behaviors that cut across class hierarchies.
For example, Car, Truck, Bus, Airplane, and CargoShip implement FuelConsumable to provide refuel, getFuelLevel, and consumeFuel methods.
Some classes implement multiple interfaces (e.g., Bus implements FuelConsumable, PassengerCarrier, and CargoCarrier) to combine capabilities.

Polymorphism
The FleetManager stores a List<Vehicle>, allowing different subclasses to coexist in the same collection.
When calling v.move(distance) or v.calculateFuelEfficiency(), the program automatically dispatches to the correct overridden method for each actual vehicle type at runtime.
The compareTo method in Vehicle also supports polymorphic sorting of mixed vehicle types by fuel efficiency.



Compilation and Execution

Open a terminal/command prompt inside the folder that contains the FleetManager package.

Compile all Java source files using :javac FleetManager/*.java

Running the program:-java FleetManager.Main


Using the CLI and Demo Features

When the program is launched, it first runs a demo that creates one sample vehicle of each type, adds them to the fleet, simulates a 100-km journey, generates a fleet report, and automatically saves the data to fleet.csv.
After the demo finishes, the command-line interface (CLI) menu appears. 
The menu allows to add or remove vehicles, start journeys, refuel all fuel-using vehicles, perform maintenance, generate a report, save or load the fleet, search by type, and list vehicles needing maintenance. Adding a vehicle asks for type, ID, model, speed, and other type-specific details, while searching or maintenance options provide quick reports about the current fleet status.




Demo Walkthrough and Expected Output

On running demo, the program prints a short demo sequence as:

Starting 100 km journey
Error moving vehicle C101: Not enough fuel to move the car.
Error moving vehicle T101: Not enough fuel to move the truck.
Error moving vehicle B101: Not enough fuel to move the bus.
Error moving vehicle A101: Not enough fuel to fly the airplane.
Sailing with cargo... CargoShip S101 traveled 100.0 km.

Fleet Report
Fleet Report:
Total vehicles: 5 
Cars: 1
Trucks: 1
Buses: 1
Airplanes: 1
CargoShips: 1
Average Efficiency: 9.5 km/l
Total Mileage: 100.0 km
Vehicles Needing Maintenance: 0

the demo automatically creates one vehicle of each type (Car, Truck, Bus, Airplane, and CargoShip) and adds them to the fleet. It then simulates a 100-kilometer journey for all vehicles, updating their mileage and consuming fuel where applicable. After the journey, the program generates and prints a detailed fleet report that includes the total number of vehicles, the count of each type, the average fuel efficiency, the total mileage covered, and the number of vehicles needing maintenance. Finally, it saves the current fleet data to a CSV file named fleet.csv for persistence. Once the demo finishes, the interactive CLI menu appears, allowing you to continue managing the fleet by adding or removing vehicles, starting new journeys, refueling, performing maintenance, or saving and loading the fleet.







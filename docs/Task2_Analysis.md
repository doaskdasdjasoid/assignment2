Task 2 – Analysis of the Current Design
1. Cohesion
Most classes in our system have high cohesion. For example, Car handles car behaviour, CarView manages the graphical interface, and DrawPanel displays the cars.
However, TimerListener has lower cohesion because it handles movement, collision detection, coordinate conversion and graphical updates. Separating these responsibilities would improve the design.
2. Coupling
Our system has several examples of tight coupling:
CarController and CarView depend on each other, creating a circular dependency.
DrawPanel depends directly on Volvo240 and Saab95.
CarController depends on Saab95 to control its turbo functionality.
These dependencies make the system harder to extend, maintain and test.
3. Dependency Inversion Principle (DIP)
 Our system partially follows DIP because CarController uses the abstract Car class to manage different cars.
 However, it also depends on concrete classes such as Saab95 and CarView. Introducing a Turbo interface and an abstraction for graphical updates would reduce these dependencies.
4. Necessary and Unnecessary Dependencies
Necessary dependencies:
Volvo240 and Saab95 inherit from Car.
Car implements Movable.
CarController uses Car to manage cars.
CarView uses DrawPanel to display cars.
CarApplication creates objects, and CarTest tests them.
Unnecessary or excessively strong dependencies:
Circular dependency between CarController and CarView.
Direct dependency between CarController and Saab95.
Dependencies between DrawPanel and concrete car models.
Dependencies between simulation logic and graphical components.
These direct dependencies could be reduced without removing the required functionality.
5. Other Design Principles
Single Responsibility Principle (SRP): TimerListener has multiple responsibilities that could be separated.
Open/Closed Principle (OCP): Adding new car models requires modifying DrawPanel and potentially CarController.
Interface Segregation Principle (ISP): Movable is a good example of a small, specialised interface. A separate Turbo interface would further improve the design.
Separation of Concerns (SoC): The system separates car behaviour and graphical representation, but simulation logic and graphical updates are still partially mixed.
6. Conclusion
Our system uses inheritance, abstraction, encapsulation and polymorphism. However, reducing tight coupling, introducing interfaces and separating responsibilities would make the system more flexible, maintainable and easier to test.

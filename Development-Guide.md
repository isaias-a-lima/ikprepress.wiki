This page provides a development guide and describes the main concepts used in the project.

## Clean Architecture

Clean Architecture is a software design philosophy that aims to separate system concerns into independent layers.

In the classic Clean Architecture diagram, dependencies point inwards. The inner layers (Entities and Use Cases) know nothing about the outer layers (Controllers, Gateways, Presenters, UI, Database). This inversion of dependencies is a key principle for achieving the benefits mentioned.

![image](https://github.com/user-attachments/assets/a157ccd9-d7ec-4fd9-ba77-a35d51291c56)


In short, Clean Architecture seeks to create robust, maintainable and adaptable systems, focusing on the clear separation of responsibilities and the independence of software layers.

## CD - Continuous Delivery
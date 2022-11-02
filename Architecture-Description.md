# Design Rationale

RetireSimple is designed to allow for extensiblilty from the open-source community and for different execution environments. Loosely speaking, the design is based on the following:

- Separatable Layers to support different execution/deployment models
	- This separation also means that a different Relational DBMS can be used with the backend
- Extensible framework core to allow for easy addition of new types of investments, investment vehicles, and analysis.
- Designed around single users, but with the ability to support multiple users in the future through containerization.
- Simple for non-technical users to use, but extensible for technical users to add new features.

Admittedly, some of these are tall orders in any project and successfully implementing such an project requires the architecture to fit this constraint in not only structure but also tooling and implementation.

# Tools

- Database: MariaDB
- Backend: C# (.NET 6), using ASP.NET, other libraries unknown
- Frontend: NodeJS w/ Typescript, using ReactJS

# Block Diagram

![Block Diagram](img/refined_arch.jpg)

# Domain Class UML

(TODO Being updated)
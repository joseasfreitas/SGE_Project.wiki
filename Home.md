# SGE Project Wiki

Welcome to the SGE project wiki, dedicated to documenting the MySQL database example showcasing the use of triggers, cursors, and procedures.

## Table of Contents

- [Introduction](#introduction)
- [Database Diagram](#database-diagram)
- [Setup Instructions](#setup-instructions)
- [SQL Scripts](#sql-scripts)

## Introduction

The SGE project provides a MySQL database setup with comprehensive examples of triggers, cursors, and procedures. It's designed to demonstrate database functionalities that can be easily replicated and customized.

## Database Diagram

Here is the diagram of the database:

![Database Diagram](https://github.com/user-attachments/assets/167f14e1-dd3c-454f-a468-179ff24cd975)

## Setup Instructions

To start using the SGE project, follow these steps:

1. **Clone the Repository:**
   - Clone this repository to your local machine using `git clone https://github.com/joseasfreitas/SGE.git`.

2. **Database Setup:**
   - Use `Database.sql` inside the `Database` folder for schema and table creation.
   - For a complete setup including triggers and sample data, use `DatabaseComplete.sql`.

3. **Visual Model (MySQL Workbench):**
   - This step is optional.
   - Open `Database.mwb` in MySQL Workbench to visualize the database schema.

4. **Running Scripts:**
   - Execute scripts located in the respective folders (`Insert`, `Queries`, etc.) within your MySQL database environment.

## SQL Scripts

Explore various SQL scripts provided in this repository:

- **Procedures:** Includes scripts like `registrar_inscricao`, `atualizar_participante`, etc.
- **Triggers:** Scripts such as `atualizar_capacidade_restante_insert`, `impedir_inscricao_lotada`, etc.
- **Functions:** Functions like `calcular_capacidade_restante` and `calcular_total_participantes`.

By following these instructions and exploring the SQL scripts, you can replicate, understand, and modify the functionalities of the SGE project according to your requirements.

Feel free to contribute, customize, and enhance the project as needed!

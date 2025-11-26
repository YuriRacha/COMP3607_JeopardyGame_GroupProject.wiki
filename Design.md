# Design Patterns Used
### **1. Strategy Pattern — File Parsing**

> The system supports multiple question file formats: CSV, JSON, and XML.
> All parsers implement the shared interface "FileParser".


> **Concrete strategies:**

> * CsvFileParser

> * JsonFileParser

> * XmlFileParser

> **Justification:**
> Allows easy extension for new formats without changing the game logic—only add a new parser class.



### **2. Factory Method (Simple Factory) — Parser Creation**

> FileParserFactory chooses the correct parser strategy based on file extension:

> * .csv → CsvFileParser  
> * .json → JsonFileParser  
> * .xml → XmlFileParser


> **Justification:**
> Keeps parser selection logic centralized and prevents tight coupling inside App.java.



### **3. Observer Pattern — Event Logging**

> The game uses an event bus to broadcast events whenever players take actions.

> **Participants:**

> * Subject: GameEventBus

> * Observer Interface: GameEventListener

> * Concrete Observer: CsvEventLogger

> **Justification:**
> Game logic does not need to know how logging is done. New observers (database logger, console logger, etc.) can be added easily.

# SOLID Principle Application

###  Single Responsibility

> Each class has only one purpose:

> * GameEngine → enforces gameplay rules

> * GameState → stores player & board state

> * FileParser → only parses files

> * CsvEventLogger → only logs events

###  Open/Closed

> Adding new:

> * file formats

> * logging behaviours

> * report types

> …requires new classes, not changes to existing classes.

###  Liskov Substitution

> Any FileParser implementation can be used wherever a parser is expected.

###  Interface Segregation

> Small, focused interfaces:

> * FileParser

> * GameEventListener

> No class is forced to implement unused methods.

###  Dependency Inversion

> GameEngine and App depend on:

> * FileParser (interface)

> * GameEventListener (interface)

> Not concrete implementations.
> This makes the system modular and testable.
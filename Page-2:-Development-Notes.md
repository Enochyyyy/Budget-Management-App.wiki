📄 Page 2: Development Notes
Title: Development Notes

Requirements Source

-- Functional requirements were derived from real-world user reviews and summarised in a structured test plan. Use cases and system requirements were mapped directly to these needs.

Design Rationale

-- PostgreSQL was selected over Firebase for its robustness, relational integrity, and suitability for structured data like budgets and transactions.

The MVC pattern was adopted to promote separation of concerns, enabling a clear distinction between logic, data, and presentation layers.

Partition testing was used to validate all functional modules.

Key Challenges

--Balancing time with robust feature delivery

--Designing clear user feedback mechanisms (e.g. for alerts and input validation)

--Ensuring that all features were testable and demonstrable within academic constraints

Improvements Considered

--Adding password encryption and authentication

--Extending budget visualisation with date filtering

--Implementing automated tests with Mocha/Jest


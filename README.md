# Socky Design

Design files of the Socky project

## Requirements

```mermaid
mindmap
    root((Non-functional))
        %% Effort
        %%     Register new expenses should take less than 20s

        Usability
            Always highlight default or most used features
            Configure splitting method must be intuitive
            Bulky add expense

        Mantainability
            As easy to mantain as possible

        Portability
            Android
            Web

        Flexibility
            We probably won't get it right first time
            New requirements should be easily added

        Integrability
            Add new features easily, like investments, etc
```

```mermaid
requirementDiagram

    direction LR

    %%%% REGISTER

    functionalRequirement register_expense {
    id: 1
    text: "User must be able
    to register expenses"
    }

    functionalRequirement categorize_expense {
    id: 1.1
    text: "User must be able to
        categorize the expenses"
    }

    register_expense - contains -> categorize_expense

    functionalRequirement subcategory {
    id: 1.1.1
    text: "Should subcategories exist?"
    }

    functionalRequirement user_category {
    id: 1.1.2
    text: "Should user-defined categories exist?"
    }

    categorize_expense - contains -> subcategory
    categorize_expense - contains -> user_category

    requirement register_effort {
    id: 1.2
    text: "Register new expenses
    should take less than 20s"
    }

    register_expense - contains -> register_effort


    functionalRequirement split_expense {
    id: 1.3
    text: "User must able to split the expense,
    configuring who paid and how to split"
    }

    register_expense - contains -> split_expense

    functionalRequirement split_method {
    id: 1.3.1
    text: "User can split equally, by shares,
    by value, and by adjustment"
    }

    split_expense - refines -> split_method

    %%%% TRANSACTION AND SETTLE

    functionalRequirement transaction {
    id: 2
    text: "User must be able to
    register transactions between users"
    }

    transaction - refines -> settle_up

    functionalRequirement settle_up {
    id: 3
    text: "User must be able to
    settle-up his debts"
    }

    functionalRequirement opt_settle_up {
    id: 3.1
    text: "Settle-up must be optimized
    to minimize transactions"
    }

    settle_up - contains -> opt_settle_up

    %%%% INFO (getters)

    functionalRequirement info {
    id: 4
    text: "User must be able to get
    all information about his expenses"
    }


    functionalRequirement balance {
    id: 4.1
    text: "User must be able to check his balance"
    }

    functionalRequirement expenses {
    id: 4.2
    text: "User must be able to see his expenses"
    }

    functionalRequirement charts {
    id: 4.3
    text: "User must be able to visualize
    his expenses in different graphs"
    }

    functionalRequirement export {
    id: 4.4
    text: "User must be able to export
    his data in CSV format"
    }

    info - contains -> balance
    info - contains -> expenses
    info - contains -> charts
    info - contains -> export

    settle_up - traces -> balance


    %%%%


```

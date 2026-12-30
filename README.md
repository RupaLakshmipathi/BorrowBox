# BorrowBox – Community-Based Item Lending Platform

**Tagline:** Borrow More. Buy Less. Share Better.

## 1. Project Overview

BorrowBox is a community-based web application that connects people who own reusable items with people who temporarily need them.

Instead of purchasing items that may only be required for a short period, users can discover and borrow items from other members of their community.

Examples include:
- Scientific calculators
- Books
- Laptops
- Sports equipment
- Umbrellas
- Tools and projectors

## 2. Problem Statement

People frequently purchase items that they need only temporarily, while other people in their community already own those items but rarely use them.

BorrowBox aims to reduce unnecessary purchases by providing a platform where community members can share and borrow reusable items.

## 3. Project Objectives

- Allow users to list items they are willing to lend.
- Enable members to discover available items.
- Allow users to request items for borrowing.
- Enable item owners to approve or reject requests.
- Track active borrowings and returned items.
- Encourage reuse and reduce unnecessary purchases.

## 4. Functional Modules

### Module 1 – Item Management

Responsible for managing item listings.

Functionalities:
- Add new items.
- View listed items.
- Edit item details.
- Delete item listings.
- Search items by name.
- Filter items by category.
- Manage item availability.

### Module 2 – Borrowing Management

Responsible for managing the borrowing lifecycle.

Functionalities:
- Create borrowing requests.
- View incoming requests.
- Approve or reject requests.
- Track active borrowings.
- Confirm item returns.
- View borrowing history.

## 5. Application Workflow

1. An item owner lists an item.
2. Another member searches for the item.
3. The member sends a borrowing request.
4. The owner approves or rejects the request.
5. Once approved, the item becomes unavailable.
6. The borrower returns the item.
7. The owner confirms the return.
8. The item becomes available again.

## 6. Technology Stack

- Frontend: HTML and CSS
- Backend: Python and Flask
- Database: SQLite
- Testing: Pytest
- Version Control: Git
- Collaboration: GitHub

## 7. Team Members

| Name | Roll Number |
|---|---|
| Kotyada Sujitha | 24PA1A05C9 |
| L.Rupa Sri | 24PA1A05D5 |

## 8. Repository Structure

```text
BorrowBox/
├── README.md
├── TASKS.md
├── requirements.txt
├── .gitignore
├── src/
│   ├── app.py
│   ├── database.py
│   ├── item_management.py
│   ├── borrowing_management.py
│   ├── templates/
│   └── static/
├── tests/
└── docs/
    └── project_details.md
```

![er_diagram.png](https://github.com/B2D-Ventures/b2d-ventures-docs/blob/main/assets/images/er_diagram.png)

### Tables Overview

- **User**: This is the foundational table that stores information about all users of the platform. Each user has a unique identifier (`id`), a `username`, an `email` (which must be unique), and a `role` that defaults to "unassigned". This table serves as the parent for other user types, ensuring a consistent structure for user-related data.

- **Admin**: This table extends the `User` table, representing administrative users who have special permissions. Each admin has a unique `id` that references the `User` table, along with a `permission` field that specifies their access rights within the system.

- **Investor**: This table also extends the `User` table, specifically for users who are investors. Each investor has an `id` that references the `User` table, along with fields for `available_funds` (the amount they can invest), and `total_invested` (the cumulative amount they have invested across deals). Both fields default to 0.00, indicating that new investors start with no funds allocated.

- **Startup**: Similar to the `Investor` table, this table represents startup users. Each startup has an `id` that references the `User` table, along with fields for `name`, `description`, `fundraising_goal`, and `total_raised`. The `fundraising_goal` indicates the target amount the startup aims to raise, while `total_raised` tracks the amount collected so far, both defaulting to 0.00.

- **Deal**: This table captures investment opportunities associated with startups. Each deal has a unique `id` and references the `Startup` table through `startup_id`. It includes various fields such as `name`, `description`, `content`, and URLs for images related to the deal. Financial fields like `allocation`, `price_per_unit`, `minimum_investment`, and `raised` track the deal's financial specifics. The `start_date` and `end_date` fields define the investment period, while `investor_count` tracks how many investors have participated. The `status` field indicates the current state of the deal, defaulting to "pending".

- **Investment**: This table records individual investments made by investors in specific deals. Each investment has a unique `id`, and it references both the `Deal` and `Investor` tables through `deal_id` and `investor_id`, respectively. The `investment_amount` field captures the amount invested, while `investment_date` records when the investment was made, defaulting to null until specified.

### Summary

This ER diagram effectively models the relationships between users, their roles, and the investment opportunities available on the platform. It establishes a clear structure for managing user data, investment deals, and financial transactions, facilitating efficient operations and interactions within the system.
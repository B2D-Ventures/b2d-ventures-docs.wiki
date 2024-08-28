![use_case_diagram.png](https://github.com/B2D-Ventures/b2d-ventures-docs/blob/main/assets/images/use_case_diagram.png)


## Brief Use Case
- **Manage Users**: Admin can view, edit, and delete user accounts.
- **Manage Deals**: Admin can approve, reject, or remove deals from the platform.
- **Manage Investments**: Admin can view and delete investments.
- **Manage Data** Rooms: Admin can view and delete data rooms.
- **Manage Meetings**: Admin can view and delete meetings.
- **View Dashboard**: Admin can access an overview of platform activities and metrics.
- **Browse Deals**: Investors can view and filter available startup deals.
- **Make Investment**: Investors can process investments in selected startups.
- **Access Data** Room: Investors can view sensitive information about startups they're interested in.
- **Schedule Meeting**: Both investors and startups can arrange meetings with each other.
- **Create Deal**: Startups can create and publish new investment opportunities.
- **Manage Data** Room: Startups can update and control access to their private data room.
- **View Investments**: Both investors and startups can track investments and their performance.
- **Manage Profile**: All users can update their profile information.
- **Authenticate**: All users must log in to access the platform.

## Casual Use Case

### Make Investment (Investor)

**Main success scenario**:
1. The investor browses available deals
2. The investor selects a startup to invest in
3. The investor accesses the startup's data room for due diligence
4. The investor decides on the investment amount
5. The investor confirms the investment
6. The system processes the investment and applies the 3% fee
7. The investment is recorded in both the investor's and startup's portfolios

**Alternative scenarios**:
- **Insufficient funds**: The system notifies the investor of insufficient funds and cancels the transaction.
- **Investment below minimum**: The system informs the investor of the minimum investment requirement and prompts for a higher amount.
- **Data room access denied**: The investor requests access to the data room, and must wait for startup approval before proceeding.

## Fully Dressed Use Case

### Create Deal (Startup)

- **Primary Actor**: Startup
- **Stakeholders**: 
    - Startup (creating the deal)
    - Admin (approving the deal)
    - Investors (potential viewers of the deal)
- **Preconditions**: 
    - The startup must be logged in and authenticated
    - The startup's profile must be complete
- **Success Guarantee**:
    - A new deal is created and submitted for admin approval
- **Main Success Scenario**:
    1. Startup accesses the "Create Deal" feature
    2. Startup fills in required deal information (business model, fundraising goals, etc.)
    3. Startup sets different funding levels and potential returns
    4. Startup uploads necessary documents to the data room
    5. Startup reviews and confirms deal details
    6. System saves the deal and marks it for admin review
    7. Admin is notified of a new deal requiring approval
- **Extensions**:
    - **Incomplete Information**: If required fields are missing, the system prompts the startup to complete them before submission.
    - **Invalid Funding Levels**: If funding levels or returns are set outside acceptable ranges, the system asks for adjustment.
- **Special Requirements**:
    - Functionality: 
        - The system must integrate with the legal agreement system.
    - Usability:
        - The deal creation interface must be intuitive, with clear guidance on required information.
    - Reliability:
        - Deal information must be saved incrementally to prevent data loss.
    - Performance:
        - Deal creation and submission should complete within 2 minutes.
    - Supportability:
        - The deal creation module must be easily updatable to accommodate changing regulations or platform requirements.
    - Security:
        - All deal information must be encrypted in transit and at rest.
- **Frequency of Occurrence**:
    - Expected to occur several times daily across all startups on the platform.
- **Open Issues**:
    - Define specific criteria for admin approval of deals.
    - Determine the process for updating deals after initial creation.
    - Establish limits on the number of active deals a startup can have.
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

### Manage Users (Admin)

**Main success scenario**:
1. Admin logs into the administrative dashboard
2. Admin navigates to the user management section
3. Admin views a list of all user accounts
4. Admin selects a specific user account to manage
5. Admin chooses to edit or delete the user account
6. Admin makes necessary changes or confirms deletion
7. System applies the changes and updates the user database
8. Admin receives confirmation of the successful action

**Alternative scenarios**:
- **User not found**: System notifies admin that the account doesn't exist, and admin returns to the user list.
- **Insufficient permissions**: System notifies admin of insufficient permissions for the chosen action, and admin is returned to the user details view.

### Browse Deals (Investor)

**Main success scenario**:
1. Investor logs into their account on the platform
2. Investor navigates to the "Browse Deals" section
3. System displays a list of available startup deals
4. Investor uses filters to narrow down deals based on preferences
5. Investor clicks on a deal that interests them
6. System displays detailed information about the selected startup
7. Investor reviews the startup's business model, financials, and fundraising goals
8. Investor decides to save the deal for later consideration
9. System confirms the deal has been added to the investor's saved list

**Alternative scenarios**:
- No deals match filters: System suggests broadening the search criteria
- Technical glitch: System displays an error message and prompts to try again later

### Access Data Room (Investor)

**Main success scenario**:
1. Investor selects a startup they're interested in from their saved deals
2. Investor requests access to the startup's data room
3. System notifies the startup of the access request
4. Startup approves the investor's request
5. System notifies the investor that access has been granted
6. Investor clicks on the "Access Data Room" button
7. System verifies the investor's credentials
8. Data room opens, displaying sensitive startup information
9. Investor reviews the confidential documents and data

**Alternative scenarios**:
- Access denied: System notifies the investor of denial
- Timeout: System logs out inactive investor for security reasons

### View Investments (Investor and Startup)

**Main success scenario**:
1. User (Investor or Startup) logs into their account
2. User navigates to the "My Investments" section
3. System displays a list of current investments
4. User selects a specific investment to view details
5. System shows comprehensive information about the investment
6. For Investors: System displays the startup's progress and returns
7. For Startups: System shows a list of investors and total funds raised
8. User can sort or filter investments based on various criteria

**Alternative scenarios**:
- No investments: System encourages browsing deals or setting up profile
- Data discrepancy: System provides option to report issue to support

### Manage Profile (All Users)

**Main success scenario**:
1. User logs into their account
2. User clicks on their profile icon or "Manage Profile" option
3. System displays the user's current profile information
4. User selects "Edit Profile"
5. System presents editable fields for various profile sections
6. User makes desired changes to their information
7. User uploads or updates their profile picture
8. User clicks "Save Changes"
9. System validates the input
10. System updates the user's profile with the new information
11. System confirms successful profile update

**Alternative scenarios**:
- Invalid input: System prompts user to correct highlighted fields
- Upload error: System notifies user and keeps current picture

### View Dashboard (Admin)

**Main success scenario**:
1. Admin logs into the administrative account
2. System displays the main admin dashboard
3. Dashboard shows key metrics
4. Admin scrolls through different sections of the dashboard
5. Admin clicks on a specific metric for more detailed information
6. System generates a detailed report for the selected metric
7. Admin reviews the report and identifies areas needing attention
8. Admin can export the report if needed

**Alternative scenarios**:
- Data loading error: System displays cached data with update time
- Unusual activity detected: System alerts admin of suspicious patterns

### Manage Investments (Admin)

**Main success scenario**:
1. Admin navigates to the "Manage Investments" section
2. System displays a list of all current investments
3. Admin can filter investments by status, date, or amount
4. Admin selects a specific investment to review
5. System shows detailed information about the investment
6. Admin verifies the investment details and compliance
7. Admin approves the investment if everything is in order
8. System updates the investment status and notifies relevant parties
9. Admin can add notes or flag the investment if needed

**Alternative scenarios**:
- Compliance issue: Admin flags investment for further review
- Investment cancellation: Admin processes cancellation and updates status

### Manage Meetings (Admin)

**Main success scenario**:
1. Admin accesses the "Manage Meetings" section
2. System displays a calendar view of all scheduled meetings
3. Admin can filter meetings by date, participants, or status
4. Admin selects a specific meeting to view details
5. System shows information about the meeting
6. Admin can edit meeting details if necessary
7. Admin can approve or reschedule pending meeting requests
8. System sends notifications to participants about any changes
9. Admin can generate a report of upcoming meetings

**Alternative scenarios**:
- Double booking: System alerts admin of scheduling conflict
- Cancellation request: Admin processes request and notifies participants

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

### Manage Users (Admin)

- **Primary Actor**: Admin
- **Stakeholders**: 
    - Admin (managing users)
    - Users (being managed)
    - Platform (maintaining user integrity)
- **Preconditions**: 
    - Admin is logged in and authenticated
    - Admin has the necessary permissions to manage users
- **Success Guarantee**:
    - User accounts are successfully viewed, edited, or deleted as required
- **Main Success Scenario**:
    1. Admin accesses the user management section of the administrative dashboard
    2. System displays a list of all user accounts
    3. Admin selects a user account to manage
    4. System displays detailed information about the selected user
    5. Admin chooses to edit or delete the user account
    6. If editing, admin makes necessary changes to user information
    7. If deleting, admin confirms the deletion
    8. System applies the changes and updates the user database
    9. System confirms successful action to the admin
- **Extensions**:
    - **4a. User account not found**:
        1. System notifies admin that the account doesn't exist
        2. Admin returns to the user list
    - **5a. Admin lacks permission for the chosen action**:
        1. System notifies admin of insufficient permissions
        2. Admin is returned to the user details view
- **Special Requirements**:
    - Security: All user data must be encrypted in transit and at rest
    - Performance: User management actions should complete within 5 seconds
    - Usability: Interface should provide clear confirmation for irreversible actions like deletion
    - Reliability: Changes must be logged for audit purposes
- **Frequency of Occurrence**: Multiple times daily

### Manage Deals (Admin)

- **Primary Actor**: Admin
- **Stakeholders**: 
    - Admin (managing deals)
    - Startups (deal creators)
    - Investors (potential viewers of deals)
    - Platform (maintaining deal integrity)
- **Preconditions**: 
    - Admin is logged in and authenticated
    - Admin has the necessary permissions to manage deals
- **Success Guarantee**:
    - Deals are successfully approved, rejected, or removed from the platform
- **Main Success Scenario**:
    1. Admin accesses the deal management section of the administrative dashboard
    2. System displays a list of all deals, highlighting those pending approval
    3. Admin selects a deal to review
    4. System displays detailed information about the selected deal
    5. Admin reviews the deal information and associated documents
    6. Admin decides to approve, reject, or remove the deal
    7. If approving, admin confirms approval and the deal becomes visible to investors
    8. If rejecting, admin provides a reason for rejection
    9. If removing, admin confirms removal of an existing deal
    10. System applies the action and updates the deal database
    11. System notifies the relevant startup of the admin's decision
    12. System confirms successful action to the admin
- **Extensions**:
    - **5a. Incomplete deal information**:
        1. Admin flags the deal as incomplete
        2. System notifies the startup to provide additional information
        3. Deal remains in pending status
    - **6a. Admin requires more information**:
        1. Admin requests additional information from the startup
        2. System notifies the startup of the request
        3. Deal remains in pending status until information is provided
- **Special Requirements**:
    - Security: All deal data must be encrypted in transit and at rest
    - Performance: Deal management actions should complete within 10 seconds
    - Usability: Interface should provide clear differentiation between pending and active deals
    - Reliability: All admin actions on deals must be logged for audit purposes
- **Frequency of Occurrence**: Multiple times daily

### Make Investment (Investor)

- **Primary Actor**: Investor
- **Stakeholders**: 
    - Investor (making the investment)
    - Startup (receiving the investment)
    - Platform (facilitating the transaction and collecting fees)
    - Admin (overseeing investments)
- **Preconditions**: 
    - Investor is logged in and authenticated
    - Investor has sufficient funds in their account
    - The selected startup deal is active and open for investment
- **Success Guarantee**:
    - Investment is successfully processed and recorded
    - Platform fee is collected
    - Both investor and startup portfolios are updated
- **Main Success Scenario**:
    1. Investor browses available deals
    2. Investor selects a startup to invest in
    3. System displays detailed information about the selected startup
    4. Investor requests access to the startup's data room
    5. Startup approves access to the data room
    6. Investor reviews information in the data room
    7. Investor decides on the investment amount
    8. System verifies the investment amount meets the minimum requirement
    9. Investor confirms the investment
    10. System processes the investment, applying the 3% platform fee
    11. System updates both the investor's and startup's portfolios
    12. System generates a confirmation of the investment for both parties
    13. System notifies the startup of the new investment
- **Extensions**:
    - **4a. Investor already has data room access**:
        1. System skips steps 4-5 and proceeds to step 6
    - **7a. Investment amount is below the minimum requirement**:
        1. System informs the investor of the minimum investment amount
        2. Investor adjusts the investment amount or cancels the transaction
    - **9a. Investor has insufficient funds**:
        1. System notifies the investor of insufficient funds
        2. Investor adds funds to their account or cancels the transaction
- **Special Requirements**:
    - Security: All financial transactions must be encrypted and securely processed
    - Performance: Investment processing should complete within 30 seconds
    - Usability: Clear confirmation and summary of the investment details before final confirmation
    - Reliability: Transaction details must be logged and a receipt generated for both parties
- **Frequency of Occurrence**: Multiple times daily

### Schedule Meeting (Investor and Startup)

- **Primary Actor**: Investor or Startup
- **Stakeholders**: 
    - Investor (scheduling or being invited to a meeting)
    - Startup (scheduling or being invited to a meeting)
    - Platform (facilitating the meeting scheduling)
- **Preconditions**: 
    - Both parties are registered and authenticated on the platform
    - There is an active deal that connects the investor and startup
- **Success Guarantee**:
    - A meeting is successfully scheduled and both parties are notified
- **Main Success Scenario**:
    1. Initiating party (Investor or Startup) accesses the meeting scheduler
    2. System displays available time slots based on both parties' calendars
    3. Initiating party selects a preferred time slot
    4. Initiating party adds meeting details (topic, duration, virtual/in-person)
    5. System sends a meeting request to the other party
    6. Other party receives and reviews the meeting request
    7. Other party accepts the meeting request
    8. System confirms the meeting and adds it to both parties' calendars
    9. System sends meeting details and any necessary links to both parties
- **Extensions**:
    - **6a. Other party rejects the meeting request**:
        1. System notifies the initiating party of the rejection
        2. Initiating party can propose a new time or cancel the meeting request
    - **6b. Other party proposes a different time**:
        1. System notifies the initiating party of the counterproposal
        2. Initiating party can accept, reject, or propose another time
- **Special Requirements**:
    - Integration: The system should integrate with common calendar applications
    - Usability: Interface should clearly show availability and conflicting time slots
    - Performance: Meeting scheduling actions should complete within 5 seconds
    - Reliability: Meeting notifications must be sent through multiple channels (email, in-app) to ensure receipt
- **Frequency of Occurrence**: Multiple times daily

### Create Deal (Startup)

- **Primary Actor**: Startup
- **Stakeholders**: 
    - Startup (creating the deal)
    - Admin (approving the deal)
    - Investors (potential viewers of the deal)
    - Platform (hosting and managing the deal)
- **Preconditions**: 
    - Startup is logged in and authenticated
    - Startup's profile is complete and verified
- **Success Guarantee**:
    - A new deal is created and submitted for admin approval
- **Main Success Scenario**:
    1. Startup accesses the "Create Deal" feature
    2. System presents a form for deal information
    3. Startup fills in required deal information (business model, fundraising goals, etc.)
    4. Startup sets different funding levels and potential returns
    5. Startup uploads necessary documents to the data room
    6. System validates all entered information
    7. Startup reviews and confirms deal details
    8. System saves the deal and marks it for admin review
    9. System notifies admin of a new deal requiring approval
    10. System confirms successful deal creation to the startup
- **Extensions**:
    - **3a. Incomplete information**:
        1. System highlights missing required fields
        2. Startup completes the missing information
    - **4a. Invalid funding levels or returns**:
        1. System notifies startup of unacceptable values
        2. Startup adjusts the values to meet platform requirements
    - **5a. Document upload failure**:
        1. System notifies startup of upload failure
        2. Startup retries upload or skips for later
    - **6a. Information validation fails**:
        1. System highlights fields that need correction
        2. Startup corrects the information and resubmits
- **Special Requirements**:
    - Security: All deal information must be encrypted in transit and at rest
    - Performance: Deal creation process should complete within 5 minutes
    - Usability: Clear guidance and tooltips for each section of the deal creation form
    - Reliability: Autosave feature to prevent data loss during creation
- **Frequency of Occurrence**: Several times daily across all startups

### Manage Data Room (Startup)

- **Primary Actor**: Startup
- **Stakeholders**: 
    - Startup (managing the data room)
    - Investors (accessing the data room)
    - Platform (hosting and securing the data room)
- **Preconditions**: 
    - Startup is logged in and authenticated
    - Startup has an active deal on the platform
- **Success Guarantee**:
    - Data room content is successfully updated or access is modified
- **Main Success Scenario**:
    1. Startup accesses their deal's data room management section
    2. System displays current data room contents and access list
    3. Startup chooses to add, remove, or update documents
    4. If adding, startup uploads new documents and sets access levels
    5. If removing, startup selects documents to remove and confirms
    6. If updating, startup replaces existing documents with new versions
    7. Startup reviews and modifies investor access to the data room
    8. System applies all changes to the data room
    9. System notifies relevant investors of any changes to their access
    10. System confirms successful updates to the startup
- **Extensions**:
    - **3a. Startup chooses to modify access settings**:
        1. System displays current access settings for each investor
        2. Startup modifies access as needed
        3. System applies new access settings
    - **4a. Document upload fails**:
        1. System notifies startup of upload failure
        2. Startup retries upload or cancels the addition
- **Special Requirements**:
    - Security: All documents must be encrypted and access tightly controlled
    - Performance: Document uploads should process within 30 seconds
    - Usability: Clear organization of documents and intuitive access management interface
    - Reliability: Version control for updated documents, with ability to revert changes
- **Frequency of Occurrence**: Multiple times weekly per active startup

### Authenticate (All Users)

- **Primary Actor**: Any User (Admin, Investor, or Startup)
- **Stakeholders**: 
    - User (attempting to authenticate)
    - Platform (verifying user credentials and granting access)
- **Preconditions**: 
    - User has a registered account on the platform
- **Success Guarantee**:
    - User is successfully authenticated and granted appropriate access to the platform
- **Main Success Scenario**:
    1. User navigates to the platform login page
    2. System presents login form
    3. User enters their username/email and password
    4. User submits the login form
    5. System verifies the credentials
    6. System grants access and redirects user to their appropriate dashboard
    7. System logs the successful login attempt
- **Extensions**:
    - **3a. User selects "Forgot Password"**:
        1. System presents password reset form
        2. User enters their email address
        3. System sends a password reset link to the user's email
        4. User resets password and returns to login
    - **5a. Invalid credentials**:
        1. System notifies user of login failure
        2. System prompts user to try again or reset password
        3. System logs the failed login attempt
    - **5b. Account locked due to multiple failed attempts**:
        1. System notifies user that the account is temporarily locked
        2. System provides instructions for account recovery
        3. System logs the account lock event
- **Special Requirements**:
    - Security: All authentication attempts must be encrypted and use secure protocols (HTTPS)
    - Performance: Authentication process should complete within 3 seconds
    - Usability: Clear error messages for failed login attempts
    - Reliability: Implement multi-factor authentication for enhanced security
- **Frequency of Occurrence**: Multiple times daily for each user







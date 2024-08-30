![use_case_diagram.png](https://github.com/B2D-Ventures/b2d-ventures-docs/blob/main/assets/images/use_case_diagram.png)


## Brief Use Case
- **Manage Users**: Admin can view and delete user accounts.
- **Manage Deals**: Admin can approve, reject, or remove deals from the platform.
- **Manage Investments**: Admin can view and delete investments.
- **Manage Meetings**: Admin can view and delete meetings.
- **View Dashboard**: Admin can access an overview of platform activities and metrics.
- **Browse Deals**: Investors can view and filter available startup deals.
- **Make Investment**: Investors can process investments in selected startups.
- **Access Data Room**: Investors can view sensitive information about startups they're interested in.
- **Schedule Meeting**: Both investors and startups can arrange meetings with each other.
- **Create Deal**: Startups can create and publish new investment opportunities for admin approval.
- **Manage Data Room**: Startups can update and control their private data room content.
- **View Investments**: Both investors and startups can track investments and their performance.
- **Authenticate**: All users must log in using Google SSO to access the platform.

## Casual Use Case

### Browse Deals (Investor)
| Aspect | Description |
|--------|-------------|
| Main success scenario | 1. Investor logs into their account on the platform<br>2. Investor navigates to the "Browse Deals" section<br>3. The system displays a list of available startup deals<br>4. Investor uses filters to narrow down deals based on preferences<br>5. Investor clicks on a deal that interests them<br>6. The system displays detailed information about the selected deal<br>7. Investor reviews the deal's financials and fundraising goals |
| Alternative scenarios | - No deals match filters: The system suggests broadening the search criteria<br>- Technical glitch: The system displays an error message and prompts to try again later |
| Image | ![investor_browse_deal.png](https://github.com/B2D-Ventures/b2d-ventures-docs/blob/main/assets/images/investor_browse_deal.png) |

### Access Data Room (Investor)
| Aspect | Description |
|--------|-------------|
| Main success scenario | 1. The investor selects a startup from browsing and sees the deal's detail<br>2. The investor requests access to the startup's data room<br>3. The system notifies the admin via email of the access request<br>4. Admin approves the investor's request<br>5. The data room automatically sends to the investor via email<br>6. Investor reviews the confidential documents and data |
| Alternative scenarios | - Access denied: The investor will not be able to see the data room |
| Image | ![investor_access_dataroom.png](https://github.com/B2D-Ventures/b2d-ventures-docs/blob/main/assets/images/investor_access_dataroom.png) |

### View Investments (Investor and Startup)
| Aspect | Description |
|--------|-------------|
| Main success scenario | 1. User (Investor or Startup) logs into their account<br>2. The user navigates to the "My Investments" section<br>3. The system displays a list of current investments<br>4. The user selects a specific investment to view details<br>5. System shows comprehensive information about the investment<br>6. For Investors: The system displays the startup's progress and returns<br>7. For Startups: The system shows a list of investors and the total funds raised |
| Alternative scenarios | - No investments: System encourages browsing deals or setting up a profile<br>- Data discrepancy: The system provides an option to report issues to support |
| Image | ![both_view_investments.png](https://github.com/B2D-Ventures/b2d-ventures-docs/blob/main/assets/images/both_view_investments.png) |

### View Dashboard (Admin)
| Aspect | Description |
|--------|-------------|
| Main success scenario | 1. Admin logs into the administrative account<br>2. System displays the main admin dashboard<br>3. Dashboard shows key metrics<br>4. Admin scrolls through different sections of the dashboard<br>5. Admin clicks on a specific metric for more detailed information |
| Alternative scenarios | - Data loading error: System displays cached data with update time<br>- Unusual activity detected: System alerts admin of suspicious patterns |
| Image | ![admin_view_dashboard.png](https://github.com/B2D-Ventures/b2d-ventures-docs/blob/main/assets/images/admin_view_dashboard.png) |

### Manage Meetings (Admin)
| Aspect | Description |
|--------|-------------|
| Main success scenario | 1. Admin accesses the "Manage Meetings" section<br>2. The system displays a table view of all scheduled meetings<br>3. Admin can filter meetings by date, participants, or status<br>4. Admin can edit meeting details if necessary<br>5. The system sends notifications to participants about any changes |
| Alternative scenarios | - Double booking: System alerts admin of scheduling conflict<br>- Cancellation request: Admin processes request and notifies participants via email |
| Image | ![admin_manage_meeting.png](https://github.com/B2D-Ventures/b2d-ventures-docs/blob/main/assets/images/admin_manage_meeting.png) |


## Fully Dressed Use Case

### Create Deal (Startup)
| Aspect | Description |
|--------|-------------|
| Primary Actor | Startup |
| Stakeholders | - Startup (creating the deal)<br>- Admin (approving the deal)<br>- Investors (potential viewers of the deal) |
| Preconditions | - The startup must be logged in and authenticated<br>- The startup's profile must be complete |
| Success Guarantee | - A new deal is created and submitted for admin approval |
| Main Success Scenario | 1. Startup accesses the "Create Deal" feature<br>2. Startup fills in required deal information (business model, fundraising goals, etc.)<br>3. Startup sets different funding levels and potential returns<br>4. Startup uploads necessary documents to the data room<br>5. Startup reviews and confirms deal details<br>6. The system saves the deal and marks it for admin review<br>7. Admin is notified of a new deal requiring approval |
| Extensions | - **Incomplete Information**: If required fields are missing, the system prompts the startup to complete them before submission.<br>- **Invalid Funding Levels**: If funding levels or returns are set outside acceptable ranges, the system asks for adjustment. |
| Special Requirements | - Functionality: The system must integrate with the legal agreement system.<br>- Usability: The deal creation interface must be intuitive, with clear guidance on required information.<br>- Reliability: Deal information must be saved incrementally to prevent data loss.<br>- Performance: Deal creation and submission should be completed within 2 minutes.<br>- Supportability: The deal creation module must be easily updatable to accommodate changing regulations or platform requirements.<br>- Security: All deal information must be encrypted in transit and at rest. |
| Frequency of Occurrence | Expected to occur several times daily across all startups on the platform. |
| Open Issues | - Define specific criteria for admin approval of deals.<br>- Determine the process for updating deals after initial creation.<br>- Establish limits on the number of active deals a startup can have. |
| Image | ![startup_create_deal.png](https://github.com/B2D-Ventures/b2d-ventures-docs/blob/main/assets/images/startup_create_deal.png) |

### Manage Users (Admin)
| Aspect | Description |
|--------|-------------|
| Primary Actor | Admin |
| Stakeholders | - Admin (managing users)<br>- Users (being managed)<br>- Platform (maintaining user integrity) |
| Preconditions | - Admin is logged in and authenticated<br>- Admin has the necessary permissions to manage users |
| Success Guarantee | - User accounts are successfully viewed, edited, or deleted as required |
| Main Success Scenario | 1. Admin accesses the user management section of the administrative dashboard<br>2. System displays a list of all user accounts<br>3. Admin selects a user account to manage<br>5. Admin chooses to delete the user account<br>7. The admin confirms the deletion<br>8. System applies the changes and updates the user database<br>9. System confirms successful action to the admin |
| Extensions | - **4a. User account not found**:<br>  1. System notifies admin via email that the account doesn't exist<br>  2. Admin returns to the user list<br>- **5a. Admin lacks permission for the chosen action**:<br>  1. System notifies admin via email of insufficient permissions<br>  2. Admin is returned to the user details view |
| Special Requirements | - Security: All user data must be encrypted in transit and at rest<br>- Performance: User management actions should be completed within 5 seconds<br>- Usability: The interface should provide clear confirmation for irreversible actions like deletion<br>- Reliability: Changes must be logged for audit purposes |
| Frequency of Occurrence | Multiple times daily |
| Image | ![admin_manage_user.png](https://github.com/B2D-Ventures/b2d-ventures-docs/blob/main/assets/images/admin_manage_user.png) |

### Manage Deals (Admin)
| Aspect | Description |
|--------|-------------|
| Primary Actor | Admin |
| Stakeholders | - Admin (managing deals)<br>- Startups (deal creators)<br>- Investors (potential viewers of deals)<br>- Platform (maintaining deal integrity) |
| Preconditions | - Admin is logged in and authenticated<br>- Admin has the necessary permissions to manage deals |
| Success Guarantee | - Deals are successfully approved, rejected, or removed from the platform |
| Main Success Scenario | 1. Admin accesses the deal management section of the administrative dashboard<br>2. The system displays a list of all deals<br>3. Admin selects a deal to review<br>6. Admin decides to approve, reject, or remove the deal<br>7. If approving, admin confirms approval and the deal becomes visible to investors<br>8. If rejecting, admin provides a reason for rejection<br>9. If removing, admin confirms removal of an existing deal<br>10. System applies the action and updates the deal database<br>11. System notifies the relevant startup via email of the admin's decision via email<br>12. System confirms successful action to the admin |
| Extensions | - **5a. Incomplete deal information**:<br>  1. Admin flags the deal as incomplete<br>  2. System notifies the startup via email to provide additional information<br>  3. Deal remains in pending status<br>- **6a. Admin requires more information**:<br>  1. Admin requests additional information from the startup<br>  2. System notifies the startup via email of the request<br>  3. Deal remains in pending status until information is provided |
| Special Requirements | - Security: All deal data must be encrypted in transit and at rest<br>- Performance: Deal management actions should complete within 10 seconds<br>- Usability: Interface should provide clear differentiation between pending and active deals<br>- Reliability: All admin actions on deals must be logged for audit purposes |
| Frequency of Occurrence | Multiple times daily |
| Image | ![admin_manage_deal.png](https://github.com/B2D-Ventures/b2d-ventures-docs/blob/main/assets/images/admin_manage_deal.png) |

### Make Investment (Investor)
| Aspect | Description |
|--------|-------------|
| Primary Actor | Investor |
| Stakeholders | - Investor (making the investment)<br>- Startup (receiving the investment)<br>- Platform (facilitating the transaction and collecting fees)<br>- Admin (overseeing investments) |
| Preconditions | - Investor is logged in and authenticated<br>- Investor has sufficient funds in their account<br>- The selected startup deal is active and open for investment |
| Success Guarantee | - Investment is successfully processed and recorded<br>- Platform fee is collected<br>- Both investor and startup portfolios are updated |
| Main Success Scenario | 1. Investor browses available deals<br>2. Investor selects a startup to invest in<br>3. System displays detailed information about the selected startup<br>4. Investor requests access to the startup's data room<br>5. Startup approves access to the data room<br>6. Investor reviews information in the data room<br>7. Investor decides on the investment amount<br>8. System verifies the investment amount meets the minimum requirement<br>9. Investor confirms the investment<br>10. System processes the investment, applying the 3% platform fee (deducted from the startup mockup fund)<br>11. System updates both the investor's and startup's portfolios<br>12. System notifies the startup via email of the new investment |
| Extensions | - **4a. Investor already has data room access**:<br>  1. System skips steps 4-5 and proceeds to step 6<br>- **7a. Investment amount is below the minimum requirement**:<br>  1. System informs the investor of the minimum investment amount<br>  2. Investor adjusts the investment amount or cancels the transaction<br>- **9a. Investor has insufficient funds**:<br>  1. System notifies the investor of insufficient funds<br>  2. Investor adds funds to their account or cancels the transaction |
| Special Requirements | - Security: All financial transactions must be encrypted and securely processed<br>- Performance: Investment processing should complete within 30 seconds<br>- Usability: Clear confirmation and summary of the investment details before final confirmation<br>- Reliability: Transaction details must be logged and a receipt generated for both parties |
| Frequency of Occurrence | Multiple times daily |
| Image | ![investor_make_investment.png](https://github.com/B2D-Ventures/b2d-ventures-docs/blob/main/assets/images/investor_make_investment.png) |

### Schedule Meeting (Investor)
| Aspect | Description |
|--------|-------------|
| Primary Actor | Investor or Startup |
| Stakeholders | - Investor (scheduling)<br>- Startup (being invited to a meeting)<br>- Platform (facilitating the meeting scheduling) |
| Preconditions | - Both parties are registered and authenticated on the platform<br>- There is an active deal that connects the investor and startup |
| Success Guarantee | - A meeting is successfully scheduled and both parties are notified |
| Main Success Scenario | 1. Investor accesses the meeting scheduler<br>2. System displays available time slots based on both parties' calendars<br>3. Initiating party selects a preferred time slot<br>4. Initiating party adds meeting details (topic, duration, virtual/in-person)<br>5. System sends a meeting request to the startup<br>6. Startup receives and reviews the meeting request<br>7. Startup accepts the meeting request<br>8. System confirms the meeting and adds it to both parties' calendars |
| Extensions | - **6a. Other party rejects the meeting request**:<br>  1. System notifies the initiating party via email of the rejection<br>  2. Initiating party can propose a new time or cancel the meeting request<br>- **6b. Other party proposes a different time**:<br>  1. System notifies the initiating party via email of the counterproposal<br>  2. Initiating party can accept, reject, or propose another time |
| Special Requirements | - Integration: The system should integrate with common calendar applications<br>- Usability: Interface should clearly show availability and conflicting time slots<br>- Performance: Meeting scheduling actions should complete within 5 seconds<br>- Reliability: Meeting notifications must be sent through multiple channels (email, in-app) to ensure receipt |
| Frequency of Occurrence | Multiple times daily |
| Image | ![investor_schedule_meeting.png](https://github.com/B2D-Ventures/b2d-ventures-docs/blob/main/assets/images/investor_schedule_meeting.png) |

### Create Deal (Startup)
| Aspect | Description |
|--------|-------------|
| Primary Actor | Startup |
| Stakeholders | - Startup (creating the deal)<br>- Admin (approving the deal)<br>- Investors (potential viewers of the deal)<br>- Platform (hosting and managing the deal) |
| Preconditions | - Startup is logged in and authenticated<br>- Startup's profile is complete and verified |
| Success Guarantee | - A new deal is created and submitted for admin approval |
| Main Success Scenario | 1. Startup accesses the "Create Deal" feature<br>2. System presents a form for deal information<br>3. Startup fills in required deal information (business model, fundraising goals, etc.)<br>4. Startup sets different funding levels and potential returns<br>5. Startup uploads necessary documents to the data room<br>6. System validates all entered information<br>7. Startup reviews and confirms deal details<br>8. System saves the deal and marks it for admin review<br>9. System notifies admin via email of a new deal requiring approval<br>10. System confirms successful deal creation to the startup |
| Extensions | - **3a. Incomplete information**:<br>  1. System highlights missing required fields<br>  2. Startup completes the missing information<br>- **4a. Invalid funding levels or returns**:<br>  1. System notifies startup via email of unacceptable values<br>  2. Startup adjusts the values to meet platform requirements<br>- **5a. Document upload failure**:<br>  1. System notifies startup via email of upload failure<br>  2. Startup retries upload or skips for later<br>- **6a. Information validation fails**:<br>  1. System highlights fields that need correction<br>  2. Startup corrects the information and resubmits |
| Special Requirements | - Security: All deal information must be encrypted in transit and at rest<br>- Performance: Deal creation process should complete within 5 minutes<br>- Usability: Clear guidance and tooltips for each section of the deal creation form<br>- Reliability: Autosave feature to prevent data loss during creation |
| Frequency of Occurrence | Several times daily across all startups |
| Image | ![startup_create_deal.png](https://github.com/B2D-Ventures/b2d-ventures-docs/blob/main/assets/images/startup_create_deal.png) |

### Manage Data Room (Admin)
| Aspect | Description |
|--------|-------------|
| Primary Actor | Admin |
| Stakeholders | - Admin (managing access to the data room)<br>- Startup (providing content for the data room)<br>- Investors (accessing the data room)<br>- Platform (hosting and securing the data room) |
| Preconditions | - Admin is logged in and authenticated<br>- Startup has an active deal on the platform |
| Success Guarantee | - Data room access requests are properly managed and content is securely maintained |
| Main Success Scenario | 1. Admin accesses the data room management section<br>2. System displays a list of pending access requests from investors<br>3. Admin reviews each request, considering the investor's profile and relevance to the startup<br>4. Admin approves or rejects each request<br>5. System updates access permissions based on admin decisions<br>6. System notifies investors of the decision via email<br>7. System confirms successful updates to the admin |
| Extensions | - **3a. Admin needs more information about an investor:**<br>  1. Admin requests additional information from the investor<br>  2. System notifies investor to provide more details<br>  3. Admin reviews updated information before making a decision<br>- **4a. Document upload fails**:<br>  1. System notifies startup via email of upload failure<br>  2. Startup retries upload or cancels the addition |
| Special Requirements | - Security: All documents must be encrypted and access tightly controlled<br>- Performance: Document uploads should process within 30 seconds<br>- Usability: Clear organization of documents and intuitive access management interface<br>- Reliability: Version control for updated documents, with ability to revert changes |
| Frequency of Occurrence | Multiple times weekly per active startup |
| Image | ![startup_create_dataroom.png](https://github.com/B2D-Ventures/b2d-ventures-docs/blob/main/assets/images/startup_create_dataroom.png) |

### Authenticate (All Users)
| Aspect | Description |
|--------|-------------|
| Primary Actor | Any User (Admin, Investor, or Startup) |
| Stakeholders | - User (attempting to authenticate)<br>- Platform (verifying user credentials and granting access)<br>- Google (providing SSO authentication) |
| Preconditions | - User has a Google account |
| Success Guarantee | - User is successfully authenticated via Google SSO and granted appropriate access to the platform<br>- User has agreed to provide access to their email and calendar |
| Main Success Scenario | 1. User navigates to the platform login page<br>2. System presents Google SSO login option<br>3. User selects Google SSO login<br>4. System redirects user to Google's authentication page<br>5. User enters their Google credentials and submits<br>6. Google authenticates the user and asks for permission to share email and calendar access with the platform<br>7. User agrees to share email and calendar access<br>8. Google redirects user back to the platform with authentication token<br>9. System verifies the token with Google<br>10. If it's the user's first login, system prompts user to select a role (Investor or Startup)<br>11. User selects their role<br>12. System records the user's role selection<br>13. System grants access and redirects user to their appropriate dashboard based on their role<br>14. System logs the successful login attempt |
| Extensions | - **5a. Invalid Google credentials**:<br>  1. Google displays error message<br>  2. User is prompted to try again or recover their Google account<br>- **7a. User denies permission for email and calendar access**:<br>  1. System informs user that these permissions are required to use the platform<br>  2. User is given option to go back and accept permissions or cancel login process<br>- **9a. Token verification fails**:<br>  1. System logs the failure<br>  2. User is redirected back to the login page with an error message<br>- **10a. Not the user's first login**:<br>  1. System skips the role selection step<br>  2. System retrieves the user's previously selected role<br>  3. System proceeds to grant access based on the existing role |
| Special Requirements | - Security: All authentication attempts must use secure protocols (HTTPS)<br>- Performance: Authentication process should complete within 5 seconds<br>- Usability: Clear instructions for Google SSO login and permission granting<br>- Reliability: Implement fallback authentication method in case of Google service disruption |
| Frequency of Occurrence | Multiple times daily for each user |
| Image | ![all_authentication.png](https://github.com/B2D-Ventures/b2d-ventures-docs/blob/main/assets/images/all_authentication.png) |

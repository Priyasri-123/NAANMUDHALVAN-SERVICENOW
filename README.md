Laptop Request Catalog Item
Platform: ServiceNow
Team ID: NM2025TMID05999

Team Leader: Priyasri E (820422104061)
Team Members: Sathiya R (820422104071), 
Swathi S (820422104081), 
Yoga Praharshitha V (820422104090)
Institution: Anjalai Ammal Mahalingam Engineering College – Department of Computer Science and Engineering

Project Overview

The Laptop Request Catalog Item project automates and streamlines the laptop request process within an organization using the ServiceNow platform.
Previously, manual or email-based request systems caused delays and data inaccuracies. This project introduces a dynamic Service Catalog Item that enables employees to easily request laptops with automated workflows, validations, and approval tracking.

Objectives

Automate and simplify the laptop request process.

Ensure accurate data collection using UI Policies and UI Actions.

Implement dynamic form fields and reset functionality for user convenience.

Enable tracking and deployment using Update Sets.

Improve workflow efficiency and employee satisfaction.

Key Features

Dynamic Form Fields: Fields such as accessories and justification appear or become mandatory based on selections.

Reset Button: Clears all fields instantly using a custom UI Action.

Automated Workflow: Handles submission, approval, and fulfillment via ServiceNow Flow Designer.

Update Set Management: Enables export/import of configurations across instances.

User-Friendly Interface: Clean design with clear instructions for request submission.

System Architecture

User Interface Layer: Employees submit laptop requests via the Service Catalog.

Business Logic Layer: Client scripts and UI policies ensure correct data entry.

Process Automation Layer: Approval and fulfillment handled automatically through workflows.

Data Storage Layer: Request details stored securely in ServiceNow’s database.

Deployment Layer: Configurations transferred through Update Sets for reusability.

Implementation Steps
1. Create Local Update Set

Track all configuration and script changes within a local update set.

2. Create Service Catalog Item

Create a catalog item named Laptop Request and add variables:

Laptop Model

Justification

Additional Accessories

Accessories Details

3. Add UI Policies

Configure dynamic behavior such as:

Showing or hiding fields based on user input.

Making fields mandatory conditionally.

4. Add UI Action (Reset Form)

Implement a client-side script to clear all fields:

function resetForm() {
  g_form.clearForm();
  alert("The form has been reset.");
}

5. Workflow Implementation

Design a workflow in Flow Designer:

Auto-approve or route requests to the manager.

Send notifications to requester and approver.

Update status to In Progress → Closed after fulfillment.

6. Export and Import Update Set

Export the update set to XML for use in another instance:

System Update Sets → Local Update Sets → Export to XML


Then import it into the target ServiceNow instance.

Tools & Technologies

Platform: ServiceNow

Modules Used: Service Catalog, Request Management, Flow Designer

Scripting Language: JavaScript (Client Scripts, UI Actions)

Environment: ServiceNow Developer Instance

Testing and Results

Verified all dynamic field behaviors and reset functionality.

Confirmed successful request submission, approval routing, and fulfillment notifications.

Demonstrated significant improvement in request processing time and accuracy.

Outcomes

Reduced manual effort and eliminated errors in data entry.

Provided transparent and trackable laptop request workflow.

Enhanced user satisfaction with dynamic and clear interfaces.

Improved IT service efficiency and organizational productivity.

Project Files

Laptop_Request_UpdateSet.xml – Contains exported configuration and scripts.

Documentation.pdf – Full project report and implementation details.

README.md – Project overview and setup guide.

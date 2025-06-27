⚡ Apartment Electrical & DG Tracker
This is a single-page interactive web application designed to help the Apartment Owners Association's Electrical Committee efficiently track electrical supplies, consumption, diesel procurement, and generator (DG) run hours.

The application allows for easy management of inventory, logging of consumption with MyGate ticket numbers, recording diesel purchases with approver details, and analyzing DG fuel consumption against run hours through an interactive chart.

✨ Features
Electrical Inventory Management:

Add, edit, and delete electrical items (e.g., LED Bulbs, Breaker Switches).

Track the quantity and location/usage details of each item.

Electrical Consumption Logging:

Record consumed electrical items, linking them to MyGate ticket numbers.

Automatically deducts consumed quantities from the inventory.

Maintains a historical log of all consumption events.

Diesel Procurement Log:

Log diesel purchases, including the approval date, liters procured, and committee member approver name.

DG Hours Tracking:

Record generator (DG) running hours.

Helps monitor DG fuel consumption trends and identify potential discrepancies.

Integrated DG Analysis:

A dynamic chart visualizes Diesel Procured vs. DG Hours Run over time.

Aids in proactive monitoring for potential fuel siphoning.

Local Data Storage: All data is saved directly in your browser's local storage, making it a private and offline-first tool.

Responsive Design: Optimized for use across various devices (desktop, tablet, mobile).

🚀 Installation & Setup
This is a single HTML file application that runs directly in your web browser. No complex server setup or database installation is required.

Prerequisites
You only need a modern web browser (like Chrome, Firefox, Edge, Safari).

Steps to Run the Application
Clone the Repository (if you haven't already):
Open your terminal or Command Prompt and run:

git clone https://github.com/yashaswi84/Electrical-tracking.git
cd Electrical-tracking

Save the Application File:

Locate the supply_tracker_spa_html immersive artifact provided in our conversation. This contains the complete HTML code for the application.

Copy all the content of that HTML code block.

In the Electrical-tracking directory (the one you just cloned), create a new file named index.html.

Paste the copied HTML code into this index.html file and save it.

Open in Your Browser:

Navigate to the Electrical-tracking directory on your computer using your file explorer.

Double-click the index.html file. It will automatically open in your default web browser.

That's it! The application should now be running in your browser.

💡 Usage
The application is structured with four main tabs for easy navigation:

Electrical Inventory:

Use the form on the left to "Add New Item" or "Edit" existing ones from the table.

Fill in Item Name, Quantity, and Location / Details.

Use the "Edit" and "Delete" buttons in the table to manage your inventory.

Consumption Log:

Select an Item from the dropdown (populated from your inventory).

Enter the Quantity Consumed and the MyGate Ticket No..

Click "Log Consumption" to deduct from inventory and add to the consumption history table.

Diesel Log:

Use the form to log new diesel purchases.

Enter the Approval Date, Liters Procured, and Approver Name.

Purchase records will appear in the table below.

DG Analysis:

Use the "Log DG Hours" form to record Date and Hours Run for your generators.

The "Diesel vs. DG Usage Trend" chart will dynamically update, showing a comparison of diesel procured (bar chart) and DG hours run (line chart) over time. This helps visualize consumption patterns.

Data Persistence
All data you enter into this application is stored locally in your web browser's localStorage. This means your data will remain even if you close and reopen the browser or refresh the page.

Important Notes on Local Storage:

Browser Specific: Data is tied to the specific browser you are using. If you use a different browser or clear your browser's data, your application data will be lost.

Device Specific: Data is not synced across multiple devices. Each device will have its own independent data.

No Cloud Sync: This version of the application does not have a backend for cloud storage or multi-user collaboration. It is designed for individual, local use.

🤝 Contributing
This project is open for improvements! If you wish to contribute:

Fork the repository.

Create your feature branch (git checkout -b feature/AmazingFeature).

Commit your changes (git commit -m 'Add some AmazingFeature').

Push to the branch (git push origin feature/AmazingFeature).

Open a Pull Request.

📄 License
Distributed under the MIT License. See LICENSE for more information (if applicable).
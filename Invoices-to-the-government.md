ERPNextAustria allows to create EBI 5.0 files for invoices to the government ("Rechnungen an den Bund").

This is required if you directly want to send an invoice to a governmental institution.

# Prerequisite
ERPNextAustria will extend the customer record with an additional section "Rechnungen an den Bund". Make sure that this is populated for governmental customers.

# Configuration
The EBI code is running on the server. However, you need to add the following custom script to your ERPNext system to enable the button "EBI 5.0 XML", which creates the transfer file from the Sales Invoice:

# Usage
Make sure to follow the sales process (Customer > Sales Order > Delivery Note > Sales Invoice). This is required for the data required for the government. Also, make sure the customer has the correct parameters (section Rechnung an den Bund).

* Create the Sales Invoice and save/submit it.
* Once submitted, press the "EBI 5.0 XML" button and the system will create the corresponding XML file
* Navigate to the billing portal of the government and import the xml.
ERPNextAustria allows to create EBI 5.0 files for invoices to the government ("Rechnungen an den Bund").

This is required if you directly want to send an invoice to a governmental institution.

# Prerequisite
ERPNextAustria will extend the customer record with an additional section "Rechnungen an den Bund". Make sure that this is populated for governmental customers.

# Configuration
The EBI code is running on the server. However, you need to add the following custom script to your ERPNext system to enable the button "EBI 5.0 XML", which creates the transfer file from the Sales Invoice:

	frappe.ui.form.on("Sales Invoice", {
	  refresh: function(frm) {
		if (frm.doc.docstatus == 1) {
		  check_and_extend_ebi(frm);
		}
	  }
	});

	function check_and_extend_ebi(frm) {
	  // check if attributes are set for governmental invoice
	  frappe.call({
		"method": "frappe.client.get",
		"args": {
		  "doctype": "Customer",
		  "name": frm.doc.customer
		},
		"callback": function(response) {
		  var customer = response.message;
		  if ((customer.auftragsreferenz) && (customer.lieferantennummer)) {
			frm.add_custom_button( __("EBI 5.0 XML"), function() {
			  create_ebi_file();
			});
		  }
		}
	  });
	}

	function create_ebi_file() {
		// generate ebi xml file
		frappe.call({
			method: 'erpnextaustria.erpnextaustria.utils.create_ebinterface_xml',
			args: {
				'sinv': cur_frm.doc.name,
			},
			callback: function(r) {
				if (r.message) {
					// prepare the xml file for download
					download("ebi_" + cur_frm.doc.name + ".xml", r.message.content);
				} 
			}
		}); 
	}

	function download(filename, content) {
		var element = document.createElement('a');
		element.setAttribute('href', 'data:application/octet-stream;charset=utf-8,' + encodeURIComponent(content));
		element.setAttribute('download', filename);
		element.style.display = 'none';
		document.body.appendChild(element);
		element.click();
		document.body.removeChild(element);
	}

# Usage
Make sure to follow the sales process (Customer > Sales Order > Delivery Note > Sales Invoice). This is required for the data required for the government. Also, make sure the customer has the correct parameters (section Rechnung an den Bund).

* Create the Sales Invoice and save/submit it.
* Once submitted, press the "EBI 5.0 XML" button and the system will create the corresponding XML file
* Navigate to the billing portal of the government and import the xml.
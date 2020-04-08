Since v0.6.0, there is a feature included that allows to get the daily currency exchange rate from the Austrian National Bank (https://www.oenb.at).

# Function
The function can be called from server or client side.

## bench call
Running

    $ bench execute erpnextaustria.erpnextaustria.utils.get_eur_exchange_rate --kwargs "{'currency': 'CHF'}"

will return x, where 1 EUR = x CHF.

You can also directly import the exchange rates into the Currency Exchange list:

    $ bench execute erpnextaustria.erpnextaustria.utils.read_exchange_rates --kwargs "{'currencies': ['CHF']}"

In the list, you can specify the exchange rates that should be imported.

## Python call
Use a code like the following to read the current rate:

    from erpnextaustria.erpnextaustria.utils import get_eur_exchange_rate
    exchange_rate = get_eur_exchange_rate("CHF")

## JavaScript call
Use a call like the following to get the current rate:

    frappe.call({
        method: 'erpnextaustria.erpnextaustria.utils.get_eur_exchange_rate',
        args: {
            'currency': 'CHF'
        },
        callback: function(r) {
            if (r.message) {
                var exchange_rate = r.message;
                console.log("1 EUR = " + exchange_rate + " CHF");
            } 
        }
    });

# Automation
If you want to import the exchange rates on an interval, for example always on the first day of the month and have it available in the system, add the following to your crontab ($ sudo crontab -e)

    1 0 * 1 * cd /home/frappe/frappe-bench && /usr/local/bin/bench execute erpnextaustria.erpnextaustria.utils.read_exchange_rates --kwargs "{'currencies': ['CHF']}"
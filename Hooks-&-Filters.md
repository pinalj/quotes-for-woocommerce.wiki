### Fetch quote setting status for a product at the front end.

```
function check_stock_status( $quote_enabled, $product_id ) {
	$_product     = wc_get_product( $product_id );
	$stock_status = $_product->get_stock_status();
	if ( 'instock' !== $stock_status ) {
		$quote_enabled = true;
	}
	return $quote_enabled;
}
add_filter( 'qwc_product_quote_enabled', 'check_stock_status', 10, 2 );
```

In the above example, if a product is available and in stock, the quote setting status is returned as is. If not (i.e. out of stock or backorders etc.) then quote is enabled for the product.
***

### Display country field in Billing at Checkout when 'Hide Address fields at Checkout' is enabled.

```
function display_billing_country( $fields ) {
	unset( $fields['billing_country'] );
	return $fields;
}
add_filter( 'qwc_hide_billing_fields_at_checkout', 'display_billing_country', 10, 1 );
add_filter( 'qwc_hide_billing_fields', 'display_billing_country', 10, 1 );
```

In the above example, we wish to display the country field in the Billing section at Checkout. Hence the field should be unset from the array to ensure it is not hidden.

Fields which can be displayed & their respective keys:

Company name - billing_company

Street Address 1 - billing_address_1

Street Address 2 - billing_address_2

State - billing_state

Town/City - billing_city

PIN/ZIP - billing_postcode

Country/Region - billing_country
***
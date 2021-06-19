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


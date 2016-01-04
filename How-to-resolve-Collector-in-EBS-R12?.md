COLLECTOR_ID is stored in the HZ_CUSTOMER_PROFILES table.
The customer profile table can be associated to a customer account as well as the customer account site use.

The one attached to the account level is mandatory, and the other one attached to the site use level is optional.

However, when the site use level customer profile exists, it should be used to  override the one from the customer account level.

[This blog post](http://oracleappstechworld.blogspot.com/2011/03/tcauseful-scripts.html) shows an interest way to get the override/defaulting logic right.

    and cp.cust_account_profile_id = (
    select max(cp2.cust_account_profile_id)
    from hz_customer_profiles cp2
    where cust_acct.cust_account_id = cp2.cust_account_id
    and (site_uses.site_use_id = cp2.site_use_id
    or
    cp2.site_use_id is null
    )) 

While I believe that this way is mostly correct, it adds the unnecessary overhead to run this correlated sub-query with the aggregate logic.  

We do not need to use this method to get equally or even better result.


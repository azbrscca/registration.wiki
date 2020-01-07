## 

The registration site makes a call to SCCA web services to verify memberships. In addition to an API key that is in `Common.php`, the SCCA whitelists ip addresses associated with each key.

The registration site has a light wrapper around the call to SCCA's services that provides a JSON response based on the member number and name provided. An example response:
```
{
scca_date: "2021-02-28",
scca_date_full: "February 28, 2021",
scca_date_ts: 1614495600,
scca_status: 1
}
```

An empty response indicates a problem. You may also see a response that look like this indicating a problem (note the date):
```
{
scca_date: "1969-12-31",
scca_date_full: "December 31, 1969",
scca_date_ts: false,
scca_status: 0,
warning: "Your membership is not active."
}
```

There have been two problems in the past. First, when the SCCA moved the web service URL and did not really tell folks. Second, since shared hosts offer no guarantees about static IP addresses, if the IP address of the web server changes the call will fail and SCCA IT services will need to be contacted to update the IP.

### Debugging

The best bet for debugging is to dump the raw response from the SCCA service to the screen and examine it using the dev site. To do this, in the `api/controllers/SccaController.php` file, and add a new line to the beginning of the `try` block that starts on line 34:
```
 34         try {
 35           echo $response; // add this!
 36           $xml = new SimpleXMLElement($response);
```

An example URL:
https://devreg.azbrscca.org/reg-api/scca?name_first=Jeff&name_last=Israel&scca_number=377920

Expected JSON response if you go to the link without adding the `echo` line to the `try` block:
```
{
scca_date: "2021-02-28",
scca_date_full: "February 28, 2021",
scca_date_ts: 1614495600,
scca_status: 1
}
```

Expected XML response, what the `echo` line would output:
```
<?xml version="1.0" encoding="utf-8"?>
<VerifyMembership>
  <MembershipDetails>
    <Expiration>02/28/2021</Expiration>
    <Status>Active</Status>
  </MembershipDetails>
</VerifyMembership>
```

If the XML response contains something about an authorization error, there is a problem with the API key of the IP address.
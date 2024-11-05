# What is Condition Monitoring?

Condition Monitoring is closely related to the Internet of Things (IoT), in which a service provider continually ensures the infrastructure the software system replies upon is available and meeting reasonable uptime, request times, etc.

## What criteria will we use to evaluate if Condition Monitoring is being effectively/actually used?
- Response time from database to website.
- Number of requests completed per second versus number of requests made per second
- Number of failed requests / total requests.
- Asserting total uptime. A reasonable number would be 2 nines, as this is a healthcare system. We should aim for one nine for now.
- Database query times.
- Regular log checks to ensure few or no outlier logs (exact number of acceptable outliers TBD).

### How does this Availability Tactic Manifest in our design?
We use condition monitoring to check our access to our remote server and database at many checkpoints through the code, most notably when retrieving data, but also when checking when users are logged in or not, when accessing a page with confidential information. This can be improved upon by setting up continual checks every X minutes to ensure the database and hosting servers are still running correctly. How frequently has yet to be determined, and would be a group discussion before reaching a final number.

### How do we plan to test whether our quality attribute objective will be met?
Through a series of tests, benchmarked and stored now and later. If the test times and results are consistent or improve, we will be meeting our targets. However, if test times decrease, we must improve our services.

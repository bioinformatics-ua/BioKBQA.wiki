To install locust, just rerun pip on requirements.txt (if don't have done it already)

You can confirm if it's installed by doing:
    
    pip show locustio

Afters installed, just make sure you're on the base folder of the project ( /biokqba ) and run:

    locust -f loadtests/db_listing.py --host=<url_to_project>

P.e. on localhost, default port, would be:

    locust -f loadtests/db_listing.py --host=http://127.0.0.1:8000

We can now run the tests using locust web interface, available on:

    http://127.0.0.1:8089

After we just need to specify number of users, and number of requests per second, and wait for result.

**Note**: The code for these tests are stored in a private repository due to privacy issues of information that cannot be made public. Soon we will be made them publicly available.
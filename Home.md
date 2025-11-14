# ACME Web Archives Portal - Steps for Publishing
The purpose of the ACME Web Archives is to collect and preserve open educational resources supported by the [Adapting Course Material for Equity Grant](https://library.gwu.edu/adapting-course-materials-for-equity-grant). The ACME Web archives is further supported by [Web Archives Program](https://library.gwu.edu/web-archives-program) of GW Libraries and Academic Innovation (LAI).

## OER Creator Opts-In and provides info about their Web Based OER
The ACME cordinators will share info about the ACME web archives with OER creators. OER creators can opt in via a [Google Form](https://forms.gle/6pA5DTXSJEoSdjKU7) that collects basic info about the web-based OER to help with metadata collection and web crawling. 

## ACME Coordinators check submission and provide savings information
ACME cordniators will check the submission form and can add information about savings for GW students (to be used as the `savings:` line in the YAML)

## LAI Web Archives Program Crawls OER
The LAI Web Archives Program will crawl the OER using web archive crawlers. Browser-based crawlers like Browsertrix-crawler typically yield the highest fidelity results. However, other tools such as those used with Archive-It may also be employed.

## LAI Web Archives Program adds content to LAI Web Archives Collections
If the OER is crawled using Archive-It, it will be automatically added to the appropriate collection.
If a non-Archive-It crawler is used, the resulting web archive data (WARC or ARC files) must be manually added to LAI’s Archive-It collections. If the data is collected within a WACZ container we may need to unzip the WACZ into just WARCs. 

Refer to: [How to add external web archive files](https://support.archive-it.org/hc/en-us/articles/360000651246-How-to-add-external-WARC-or-ARC-files-to-Archive-It-collections)

Note: A seed should be added to the appropriate Archive-It collection (Collection ID: 5184).

## LAI Web Archives Program updates ACME Web Archives Portal 
To update the ACME Web Archives portal
1. Add the archive files (WARC or WACZ) to the assets folder.
2. Create a new item in the portal’s YAML file using the information provided by the OER creator (e.g., author(s), title).
3. Run the Ruby script: `_plugins/generate_publications.rb`

## Deploy Updated Version to S3 Bucket
We are currently using an [AWS S3 Bucket to host the static site](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html). We can run Jekyll locally to update the _site files and copy these to the S3 bucket. 
1. Run Jekyll locally to generate the updated site files: `bundle exec jekyll serve`
2. Copy the contents of the _site directory to the S3 bucket.
 


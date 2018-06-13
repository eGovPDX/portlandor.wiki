In POWR-205, the integration of ResourceSpace (RS), or potentially a different digital asset manager (DAM), was analyzed for potential integration with Drupal. Three main main approaches were considered.

## Assumptions
1. Any approach we take will absorb or replace the ResourceSpace implementation created for the Water Bureau.
1. DAM functionality will be used by all city bureaus.
1. We do not want to host or manage non-public media in the public site; unlike the current implementation of POG, internal resources will reside in a dedicated intranet.

## Approach 1: Manage and host all media in ResourceSpace
* RS is the single source for all resources used in POWR, both public and private.
* All bureaus are on-boarded to use RS to manage their resources.
* A custom media selector moduleis created within Drupal/POWR that allows editors to search public RS collections via the RS API, select resources, and link to them in POWR.
* Images and other files are only linked in POWR; all source files are stored in RS.
* Image styles/sizes are synchronized between Drupal and RS, either manually or through a custom automated process.
* Custom Drupal module intercepts media queries and links to the appropriate image sizes/styles in RS.
* Only resources in public RS collections can be linked in POWR, so granular collection permissions are not needed on the Drupal side.
* Custom media types can be created in Drupal that would support external resource references, while still utilizing taxonomies in Drupal.

### PROS:
* Single repository for all resources; no duplication between POWR and RS instances.
* Preserves all functionality of RS.

### CONS:
* Requires even incidental images to be uploaded and managed in RS.
* Public and private resources are stored and managed in the same system.
* Editors would need to use a custom media uploader in Drupal that is more complex than the default Drupal uploader, or would have to jump between Drupal and RS and be trained in both.
* Performance considerations--the RS implementation would need to replicate the high-speed CDN functionality already available in Pantheon for file resources.
* ADFS SSO may not provide sufficient permissions granularity, so permissions may need to be duplicated in both Drupal and RS.
* Image styles/sizes need to be synchronized between Drupal and RS.


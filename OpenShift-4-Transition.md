# PRIME - OpenShift 4 Transition

As required by the BCDevExchange, the PRIME project will be moving from OpenShift 3 to OpenShift 4 between the period from September 2020 to February 2021. While some items will remain unchanged as they are not impacted, there are changes from both OpenShift and the BCDevExchange's Platform Services team that will force us to necessarily alter or re-write certain components within our pipeline.

## Impacting Changes

### No changes expected on...
* **All existing templates**, from 3.11 to 4.x, will not see any changes. Therefore, we should not see any impact to how we construct routes, services, as well as our build and deployment configurations.
* **Any resources**, including but not limited to, Secrets, and Config Maps.
 
### OpenShift related changes
1. **Service Catalog will no longer be available**: OpenShift 4 will see the end of the Service Catalog, and will unfortunately leave PRIME unable to leverage any services supported by the BCDevExchange Platform Services. Therefore, all services and apps will need to be deployed via some form of Infrastructure as Code (IaC). This will need to be taken into account as part of our future deployment of Patroni, the choice made by the PRIME team as the high availability solution for the application's PostgreSQL database. While this was supported and provided by Platform Services via the Service Catalog, PRIME will now be responsible for implementing it instead.
2. **Local storage will now need to be implemented with the Local Storage Operator**, in lieu of the Local Storage Provisioner Method in 3.11. While none of the components of the PRIME app have been found to utilize it, it is still an important change noted in Red Hat's documentation of the differences between OpenShift 3 and 4.

### BCDevExchange Platform Services related changes
1. **Jenkins will no longer be supported**: PRIME has received information from the Platform Services team at the BCDevExchange that Jenkins will no longer be supported. When asked about other solutions, the Platform Services team did lean towards Kubernetes' built-in solution, Tekton. However, all products will have the choice to investigate and support their own solutions. A viable candidate that has been explored by several teams is GitHub Actions.
2. **No use of OpenShift's Cluster Application Migration tool**: Given that this is a new architecture and a new platform altogether, it is recommended that PRIME be rebuilt from scratch as this will reduce complexity. The pipeline can then be rebuilt in such a way that we can iron out issues related to OpenShift 4, rather than translate our existing pipeline. Additionally, this will allow us to build from new and remove any pre-existing issues we may have had with our existing pipeline.

## Proposed Plan
For our transition to OpenShift 4, the following is suggested as requiring action in order to ensure its success:

#### 1. Replace Jenkins with GitHub Actions
GitHub Actions supports PRIME's DevOps approach; our pipeline should be heavily IaC. Jenkins, hosted on OpenShift (tools project) currently ingests/checkouts a significant amount of the DevOps component of the repository onto an instance that PRIME has running within OpenShift. Additionally, because of limitations imposed by the platform, space and control issues are frequent. BCDevExchange's Platform Services team have already raised the issue that Jenkins may no longer be supported in OpenShift 4. Switching to GitHub Actions would not only remove these barriers as well remove any dependence on another team that may/may not support tooling PRIME relies on, but would help to centralize our workflow onto GitHub. With GitHub Actions, for example, we would be able to leverage:
* Actions built by GitHub, or the open source community to streamline our deployment process (i.e. automatic versioning), official and non-official;
* OpenShift Actions to deploy our already-built templates (supported by Red Hat/IBM); and
* Integrate plugins/services such as Code Climate, among others.

GitHub Actions are written in YAML, a format already known to the PRIME team and currently in use for its OpenShift templates.

#### 2. Port existing Bash shell scripts, if appropriate, to another language
GitHub Actions supports script execution within its YAML files, whether it be for Bash or other languages. While Bash is useful for container level changes, other items in each repository do not necessarily need to be Bash in and of itself. Having Bash scripts in multiple locations, performing a variety of different tasks, makes maintaining them challenging. Additionally, the additional complexity makes scaling any part of the pipeline difficult. Therefore, any bash script that does not perform container/system level modifications should be ported over to another language, or integrated into the respective application component (i.e. anything related to Document Manager migrations should be in the Document Manager's migration script).

#### 3. Replace SonarQube with Code Climate
SonarQube is currently hosted on OpenShift (tools project), and consumes a significant amount of resources when running; almost on par with Jenkins. As part of off-loading all tooling from OpenShift (in the event that it were to go down and become unavailable, therefore halting all development) in favour of more GitHub-centric tooling, this would allow for a better workflow experience for developers and DevOps alike. The PRIME team would have all of the static code analysis results right inside the repository itself, with no expectation to context switch and access a completely different application to review bugs and potential issues that were found. Additionally, as an open source project, Code Climate would be free to use.


***


### Existing Development and Transfer to OpenShift 4
We will continue to develop simultaneously in OpenShift 3 as work begins on PRIME's transition to OpenShift 4. Transition work would solely focus on DevOps components, including the CI/CD pipeline and its respective processes (e.g. construction of new GitHub Actions YAML templates, etc.). Therefore, versions of PRIME would be the same on both platforms with the exception of data. 

#### Data Migration
As data will differ between the two platforms, a small outage window (of approx. 4-6 hours, accounting for potential contingency events) would be needed to migrate data from Persistent Volume Claims (PVCs) from OpenShift 3 to OpenShift 4. This includes:
* Metabase PostgreSQL database
* PRIME PostgreSQL database
* Document Manager stored documents (if possible)

#### Note on expected amount of time to transfer
Although it is mentioned that the transfer window would go into February 2021 (when the BCDevExchange shuts down the OpenShift 3 platform), PRIME should not require the entire period. It would, however, benefit from an extended period to help work out any kinks in the new pipeline, as well as potentially aiding the Platform Services team with finding bugs/issues. The necessary amount of time required to complete this transition will be defined by the required estimated tickets' complexity and difficulty.
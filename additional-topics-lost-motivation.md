# Ideas I Lost Motivation For

The main reason for this is because this isn't completely fictitious

It would be better to build something new that is, and has my name on it to implement all these ideas

Some of them I've mentioned in the commit messages as I was building out the solution, and others were kept to myself

* Stronger security for the Azure Storage account
* Implementing the Azure Key Vault for secret storage
* Completing the API versioning strategy
  * There's not much left here
* Rewriting `appsettings.json` to make it more POCO-friendly, and include validation on build
* Including all types of tests including unit, ui, load, stress, as well as chaos engineering
  * I still have to learn these of course
* Adding Elasticsearch and Kibana to the Azure solution
* Lifting Kubernetes out of the System-Degraded state
* Implementing Helm
* Implementing an equivalent infrastructure as code solution with Terraform
  * This may still come around later as I want to prep for and earn the Terraform certification
* Making the solution multi-cloud, supporting both Azure and AWS
  * The only thing I know about AWS is that it exists 😂, however AWS is in my distant future, and may be built along with a new totally fictitious solution in my free time
* Making the solution multi-region
  * This is not that difficult, the `location` would become parameterized in the pipelines and a matrix would come in to deploy the same infrastructure and solution to multiple regions
* GitHub Actions equivalent pipelines

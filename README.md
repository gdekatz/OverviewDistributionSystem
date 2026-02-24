# OverviewDistributionSystem

This is only a high-level overview of a project that was built for ingestion purposes. The actual project itself is not being shared.

The idea came to me while I was responding to a Self-Hosted Integration Runtime (SHIR) that was consistently running hot. I had long noticed that SHIR effectively operates with a concurrency ratio of about 1.5, meaning a 4-core VM can only run around 6 pipelines concurrently.

While the copy activity in Data Factory can write multiple files to a storage account concurrently, this does not behave the same way with SHIR. You can configure the row size per file, but the writes still execute consecutively, not in parallel.

So, like any overly confident programmer, I believed I could do it better—and this time, I was right.

The same pipelines that ran on SHIR via Data Factory caused the VMs to run extremely hot. With three Integration Runtime nodes (ADF’s limit is four), CPU usage constantly fluctuated between 80% and 100%.

After implementing the new system (si_app), CPU usage barely reached 20%, even with the file concurrency set to five files at a time.

On average, ingestion was eight times faster. Even when the system was configured to write files consecutively, it was still around 40% faster than the original SHIR-based approach.

Not bad for a relatively small application: the distribution component is 18 MB, the agent is 40 MB, and the query module is 8 MB. The architecture was also designed with failover in mind, allowing the system to continue operating seamlessly in the event of node or component failure.

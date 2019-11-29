# Jira Flow Metrics

Jira flow metrics is a WPF .NET application designed to query issues from Jira through API and then analyze them using flow metrics like Cycle time, Work in Progress in charts like Cumulative Flow Diagram, Cycle Time Scatterplot and Cycle Time Histogram.

## Usage

The application requires .NET 4.7.2 installed to work correctly.

The release a simple ZIP file with binaries. There is no installer yet. Simply extract the files anywhere. Start the application using **JiraFlowMetrics.exe**

### Jira update

First screen is to connecting Jira, downloading issues, and caching them locally. To update issues from Jira, enter Jira's URL, user name and password and key of project to load issues from. First time update is run, all issues from given project are loaded into local cache. Subsequent updates only load updates for issues that were changes since last update. Updating first time might take few minutes. Subsequent updates should be faster.

The local cache exist primarily as performance optimization, as querying necessary information for relevant issues can take lots of time.

### Story filtering

Right now, there is hard-coded filter where only specific issues are used. These are stories of Type _Story _or _Bug_, which's Resolution is not _Cancelled _or _Duplicate _and which's Status _Withdrawn _or _On Hold_.

### Story state and filtering

One difficulty of analyzing state transitions and cycle time is that states can go back in Jira. This is not allowed for any of the subsequent analysis. This screen contains settings to fix this kind of behavior. Simply use arrows to setup appropriate order of states for "Filtered states" from available states. When an issue's state is analyzed, the first time issue's state is changed to given state, it stays there and doesn't change even when issue's original state goes back in the list. The issue is considered complete when last state is reached. Cycle time is calculate as time between first and last state.

Another difficulty is that stories can be set to states that don't indicate any work or activity. Reset states is list of such states. Once issue is set to this state, all of it's progress is reset and starts again. This can happen multiple times.


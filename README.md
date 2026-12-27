# Jira Cloud can't reach your GitLab?

Your GitLab sits behind the company firewall, Jira is in the cloud, and the Development panel is empty. Annoying, but at least it's easy to check why.

## Check it first

Run this from outside your network, on your phone's hotspot for example:

```shell
curl --include "https://gitlab.example.com/-/jira_connect/oauth_application_id"
```

- **You get JSON:** the firewall isn't your problem. Check that GitLab can reach `*.atlassian.net`.
- **It times out or shows an error page:** it's most likely the firewall. The official app [needs a GitLab it can reach from the internet](https://docs.gitlab.com/administration/settings/jira_cloud_app/).

## What you can do

| If you... | Try | Watch out for |
|---|---|---|
| only need commits linked to issues | GitLab's built-in Jira integration | The Development panel stays empty |
| can open one locked-down path | The official app behind a reverse proxy | Security has to say yes |
| can't open anything | An app that uses GitLab hooks: [On-Prem Git & SVN](https://marketplace.atlassian.com/apps/3886630403/on-prem-git-svn-for-jira-cloud), [BastionTrail](https://marketplace.atlassian.com/apps/2261345884/bastiontrail-self-hosted-git-audit-trail-for-jira) or [Self-Managed Connector](https://dev.to/rditproducts/jira-cloud-cant-reach-your-self-managed-gitlab-4-ways-to-fix-it-4nh1) | Don't count on your old commits showing up. BastionTrail sends data through its own servers |
| like writing scripts | [Jira's development info API](https://developer.atlassian.com/cloud/jira/software/rest/api-group-development-information/) | It's yours to fix after every upgrade |

## Want to know when there's an easier way?

We're working on a small agent that will fix this without opening your firewall. It'll run inside your network and only send data out, so commits, merge requests, pipelines and deployments show up in Jira on their own.

[Join the waitlist](https://jira-gitlab-firewall-guide.vercel.app/?src=github#early-list). It's free, and we'll email you when it's out.

Solved it another way? Open an issue and tell us how, and we'll add it here.

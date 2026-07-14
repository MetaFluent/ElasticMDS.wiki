# Elastic MDS

Elastic MDS is MetaFluent's elastic Market Data System: an enterprise-class platform for
distributing real-time and non-real-time content to scalable applications through the
industry-standard APIs you already know - **JMS, JDBC, SQL, and REST**. If you know those,
you already know how to use Elastic MDS.

Elastic MDS is built on the **StreamLens** integration framework.

> The documentation is being authored in priority order. Tracked in MetaFluent/IssueTracking#586.

## Start here

- **Evaluating?** [[Quick Start|Quick-Start]] - stand up a consolidated deployment with a simulator and watch data flow.
- **Architect?** [[Architecture: Basics|Architecture-Basics]], then [[Architecture: Advanced|Architecture-Advanced]].
- **Building an application?** [[JMS|Develop-JMS]], [[JDBC|Develop-JDBC]], or [[REST / API|Develop-REST]].
- **Deploying / operating?** [[Deployment: Basics|Deployment-Basics]] and [[Monitoring & Diagnostics|Operations-Monitoring]].
- **Configuring / tuning?** [[Configuration: Basics|Configuration-Basics]].

New terms are defined in the [[Glossary]].

## Already a MetaFluent v5 user?

Your application code is compatible. The one change to know about is the new topic context
model ("MarketData") and the corresponding topic syntax - see [[JMS Application Development|Develop-JMS]].

| Date       | Target Audience                                     |
|------------|-----------------------------------------------------|
| 10.12.2026 | Technical decision makers working with Databricks   |

# Letting Non-Technical Teams Build on Databricks Without Losing Control
Databricks is used by a wide range of people with very different goals and technical skills. Whether you are a data engineer designing a complex governance model in Unity Catalog or a manager who just wants to find the right numbers, chances are that for a while now, the most important button in your Databricks UI has been the little sparkle icon in the top right corner that opens Genie Code.

Under the hood, Genie Code runs on the same kind of frontier models you probably use elsewhere, too. What makes it more capable than a plain chat window is not the model itself, but everything the platform gives it: tools, permissions and, above all, context. A coding agent in your IDE knows your application. Genie Code knows your business. It sees your tables and their lineage, your Unity Catalog metadata and permissions, your jobs, pipelines and their logs. In many companies, Databricks is where the data of almost every department ends up, and since the platform now also hosts applications (Databricks Apps) and operational databases (Lakebase), more and more of the software built on top of that data lives there, too. Genie Code can see all of it.

For an experienced engineer, this is convenient: in most other environments, you would spend a lot of effort collecting the right context and connecting your agent to half a dozen systems. For a non-technical person, it is a game changer. Knowing which context an agent needs to make good decisions is exactly the skill they usually lack, and on Databricks, the platform supplies it. A product owner without any engineering background can now go from an idea to a working pipeline and web app in an afternoon. And few engineering platforms have as many non-technical users as Databricks: analysts, controllers, product owners, managers. Put these together, and self-service development, where business teams build their own data products and applications, suddenly becomes realistic on a scale that wasn't possible before.

I think this is great news. The people closest to a business problem are often the ones best placed to solve it. When they build the solution themselves, the classic chain of "the customer wants X, the business analyst understands Y, the engineer builds Z" disappears.

But context only solves half of the problem. It helps the agent produce good results. It doesn't help a non-technical person judge whether those results are correct, secure and ready for production. That judgment still requires engineering expertise, and so does everything around it: running and monitoring the platform, governing access, optimizing workloads and advising the teams that build on it. At the same time, AI has become powerful enough to let all of us work well beyond our own circle of competence. Both things are true at once: AI offers enormous potential for self-service, but you can't simply let non-technical people develop with it as if they were engineers.

Someone still has to answer the questions that come after the demo:
- Who fixes the pipeline when the source schema changes?
- Who notices that the app reads customer data it shouldn't?
- Who notices that a team has shared its app with people outside the company?
- Who decides whether the four almost identical tables that three teams created for the same KPI are a problem at all?

Whether or not a platform supports self-service, none of these questions are new. What is new is the scale. Successful self-service multiplies the number of people creating things on the platform, but not the number of people used to answering these questions.

So the interesting question for us engineers is: how do we build an environment in which non-technical people can do as much as possible on their own, while we provide the guidance and guardrails that keep the platform secure, maintainable and free of chaos?

This is not a story about AI replacing engineers. It is a story about engineers changing what they build. Our most valuable output is less and less the pipelines we build ourselves, and more and more the environment in which others can build safely. That means permissions that make the right thing easy and the dangerous thing impossible, dev and prod environments that separate experimenting from operating, automated checks that catch what a non-engineer would never think to check, and a release process light enough that people actually use it. Platform teams call this a *paved road*: the easiest way to get something done should also be the right way.

Building that road is harder than it sounds, because "non-technical" is not one group. A manager who never wants to see a line of code, an analyst who writes SQL all day and a data scientist who would rather work in VS Code than in the browser all need different freedoms and different guardrails.

This article is not a list of theoretical best practices. It is based on a real project in which we built such a paved road for a large enterprise Databricks platform, and I will be honest about where it held up and where it didn't. We will look at:
- what we gain when non-technical colleagues build their own analytics and software solutions,
- what can go wrong, and which of the usual worries are actually worth worrying about,
- the different levels between "technical" and "non-technical", and how to serve each of them,
- the guardrails we built: permissions, separate dev and prod environments, automated checks and controlled releases,
- how to split responsibility for data quality, security and operations between the platform team and the business teams,
- what onboarding a new self-service team looks like, and when self-service is not the right answer at all,
- and my own experience: what worked, what didn't, and the lessons that seem obvious in hindsight but that I completely missed at first.
TODO: make sure this list is up to date and in sync with the structure of the article when its finished
The examples are Databricks-specific, but the underlying problem is not. If you run any shared data or development platform and your users have started building things with AI, you will likely find that most of the principles in this article apply to you as well. I will point out where they do.

TODO: Some parts of this intro might already go too deep... doublecheck whether to move some ov it in the respective chapters instead. Essentailly the Intro should simply state: "Ai is powerful as we all know. AI in Databricks even more so because of all the context. We still shouldnt let everybody work on their own if they dont know what they are doing. so the questions becomes how do we enable people and by that get all the advantages of self service but mitigating the disadvantages and risks. This is my real world experience with it."

## The Landscape
Let's start by first getting a clear picture about the type of organisation and underlying architecture. Essentially, we are talking about what i consider a typical enterprise Databricks environment that serves as the central data platform for a large company.

Company Structure:
- Imagine some large company with lots of different data sources, domains and departments. Their core business is not related to IT, so you have lots of stakeholders and teams who have no idea about programming, data engineering or databricks. Yet almost all of them have analytics or automation usecases, which would make sense to move into databricks. Many departments still do their analytics in cumbersome, error prone and unscalable manual excel work. Others tried vibecoding something on their local machine or tried another service in the company that didnt quite work for them. Some of them are even unaware of Databricks or reluctant to automate their tasks there, but higher management wants to support the entire company moving their data and applications into databricks so they were asked to consider it.

- But a large company like this of course also has technical departments: 
    - Software Engineers -> developing software mostly outside of databricks and only rarely request some data (Reverse ETL), and build some of the OLTP systems which databricks ingests regularily as their OLAP counterpart
    - ML/AI Engineers -> Similar to Software Engineers only that they might have more often the need to work with databricks as the Software Engineers. But in the end they are mostly just consumers like the other departments, but with more technical ability
    -  Data Engineers: Main responsibility for the Databricks Platform -> maintain it, develop in it, responsible for dev and prod environment in almost all aspects; Up until now they have been the only ones contributing code to the Databricks Environment (personal workspaces for experimentations aside)
    - Platform & Dev/Ops Engineers  Manage both on prem and cloud ressources -> must work with Data Engineers when it comes to Networking or other issues that overlap with the cloudprovider our databricks is hosted on.

**Long Story Short: There is an abundance of stakeholders and teams waiting for the very limited amount of data engineers to develop, maintain, deploy and monitor their apps, dashboards and data structures.**

To deal with this we ha
There are 3 WOrkspaces:
- Sandboxing Environment: For experimentation. People can request a few hundred dollars of budget and use those for experimentation and prototyping. Instable -> gets whiped every week completly for cost efficiency. Relatively unsafe: only bare minimum in firewall and networking restrictions -> therefore also no productive data is allowed here. Ungoverened -> The platform Team does not manage this. Non technical teams have been playing around here forever and over the time have developed apps and dashboards which they would like to use productively
- dev
- prod

The Datalandscape resembles something like data mesh as we have clearly separated catalogs by

## The Promise and the Mess
<!-- What happens without guardrails: duplicate tables and apps, orphaned datasets, runaway costs. -->
Promise: 
- Higher Development velocity because number of people developing multiplies
- immense save of costs because it multiplies without having to hire expensive engineers or new people at all
- Higher Quality of development (at least for products with low to medium complexity) because requirements are clearer than ever.
- 


## The Project
<!-- Anonymized real-world setup: who the teams were, what they wanted to build. -->

## Building the Guardrails
### Permissions
### Separate Dev and Prod Environments
### Automated Checks and Controlled Releases

## What Worked - and What Didn't

## Where Humans Still Need to Be in the Loop
<!-- Coaching, reviews, onboarding. -->

## Who Owns What?
<!-- Splitting responsibility for data quality, cost, and operations between platform team and business teams. -->

## Conclusion: Real Autonomy Without Losing Control of the Platform




Notes / ideas for later:
- Adoption in Team major challenge: Aleksander (gatekeeping type) complained that non technical people shouldnt have anything but read rights even in the dev environment. At the same time: non technical people complaining about restrictions. Also some overestimate their technical skill -> dismissing guardrails, others underestimat ability to work autonomously with AI -> keep asking us many unnecessary questions
- Different types of people: highly technical and familiar with databricks(Data(-Platform)-Engineers and AI engineers), technical but from other fields (SE, ML Engineers, Data Scientists), slightly technical (Data Analysts, Business Analysts), non technical (managers, endusers). Each type needs to be adressed differently which is a major challenge. Non technical might have high resistance vs working outside of the datbaricks UI and wants to be exposed as little as possible to scary looking code. more technical might be excited to work in vsCode or even dismiss working purely in natural language in teh browser. --> How do we address each of them?
- multirep vs monorepo (more separation, safety and less confusion for them with multirepo?!)
- Summary: das ist der prozess wenn ein neues self service team kommt: Bestandsaufnahme: Welche skills bringen sie mit, was erwarten sie sich von databricks -> ist das überhaupt eine geeignete idee? lieber andere platform nutzen oder lieber kein self service weil nicht jeder usecase self service geeignet ist!! (beispiel besonders sensible Daten oder extrem umfangreiche komplexe app kombiniert mit extrem schlechten technischen wissen des teams) -> clonen des template (CI/CD) -> Aufsetzen der Rollen und des Catalogs (IaC) -> Onboarding meetings: Ein dummy feature mit ihnen Entwickeln -> auf dev deployen -> auf prod deployen, dabei sicherstellen dass Berechtigungen so sind wie wir uns das vorgestellt haben (sowohl in dbx als auch PRs mergen etc)
- Downside/verbesserungspotential: Wir müssen releases auf prod managen und PRs reviewen von apps mit denen wir fachlich nichts zu tun haben... letztlich suchen wir also nur nach verbotenem verhalten (beispiele finden). Das kann man evtl auch noch wegautomatisieren durch KI agenten ersetzen. Wenn 10 Teams 1-2 mal die Woche einen release haben sind das ca 15 Reviews -> also immernoch viel aufwand für die data engineers, wenn man das nicht noch weiter verbessert.
- Freigabe prozess - 4 Augenprinzip: Interessenten beantragen bei uns Zugriffsrolle, wir leiten request über service portal an den Fachbereich (also die betreiber der app) weiter NUR wenn aus unserer Sicht nichts dagegen Spricht (z.B. Email die nicht zu unserer Firma gehört). Dann müssen die einmal bestätigen "ja diese person darf unsere Daten wirklich sehen (in 95% der Fälle können wir Data engineers das nicht beurteilen, weil wir ja nichtmal das Business bzw die Daten im detail kennen)
- Open question: Wie gut müssen wir die Anwendung und Daten noch verstehen: Einerseits ist die Idee gar nicht, weil wir nurnoch den sicheren Betrieb und die Platform dahinter managen wollen. Aber beim Thema datensicherheit verschwimmen die verantworlichkeiten: Sensible Daten/Maskierung kann nötig sein... in der praxis zeigt sich: die Teams wollen dass es halt funktioniert und machen sich kaum gedanken um PII etc. Sich einfach der Verantwortung aus prinzip zu entziehen wäre für die data engineers in meinen Augen also auch nicht Richtig. Gleichzeitig ist es eine große Challenge bei 30 laufenden dashboards und Anwendungen noch einen guten überlblick zu behalten. -> Lösungen brainstormen und erklären
- Verantwortlichkeiten: Wenn ein Team eine unzulässige REST API anzapft oder business fehler macht/ bugs in der app hat deren verantwortung. wenn sie die App für Leute außerhalb der Firma freigeben unsere Verantwortung (guardrails sollten das verhindern), wenn sie die App an Leute freigeben innerhalb der Firma die es eigentlich nicht sehen dürften: geteilte verantwortung
- explaining that business people are in some ways the better developers because they know better than others what they need. So many issues in Software Engineering stem from information lost in translation. there are so many memes about it: customer wants X -> Business Analyst understands Y -> Engineer builds Z. When we enable the customer/user to build the app himself a major problem in SE is solved
- How we managed costs: your company strucutre devides how finely grained costs have to be cut. for us it was one bill per department. We solved this by simply giving each department its own compute since compute is what causes costs (but also doublecheck that this is a best practice... are there maybe other ways with tags or so?? are there edge cases where compute needs to be shared?? what then??)
- the four almost identical tables three teams created for the same KPI?: Make sure we discuss at some point this common issue (do we even care? what is the big harm? Sure there are edge cases for extremly expensive pipeliens and we can discuss those but most data is not massive and most pipelines are cheap to run, are they not? i still need to think about this but first intuition is that i prefer decoupled departments at the cost of some duplication - similar to the microservice idea: you gain decoupling at the cost of more duplication, if that makes sense)
- Who fixes the pipeline when the source schema changes? --> this hints at interdependence: What if department A needs data that department B owns... maye one rule should be that self service only happens in completly isolated environments. As soon as there are data or services that multiple teams depend on they need to be either managed by data engineers. Also check whether data contracts are woth mentioning here
- At some point talk about data contracts: what problems they solve, how exactly we worked with them, how you get non technical teams to work with them
- Problem mit Daniel: Kann nicht aus VSCode arbeiten wegen local restrictions (keine CLIs bedienbar, kein copiloit, ...) musss aus dbx arbeiten kann dann aber keine neuen dateien in seiner app erstellen weil er nur CAN EDIT hat. Er brächte CAN MANAGE um neue dateien erstellen zu können -> weirder worflow wo er in databricks edited und über local CI/CD pipeline neue files nach dbx pushen muss --> erst nochmal recherchieren ob ich mich da nicht nur blöd angestellt hab und es eigtl ne gute lösung gegeben hätte
- Fazit: For internal use self service is great: if you are the main user of your app you are a great developer. For external services we shoul dstill let professionals do the job! also with very high complexity tasks of course. But the reality is: the majority of products on databricks are simple dashboards, KPIs and visualizations for people inside the company. Most apps dont cause a company wide outage or million dollar schäden when they are down or contain a bug. There are these famouse studies about how most dashboardss are opened less than twice in their entire lifespan. When we let people build this stuff themselves the data engineers can focus again on the critical parts. 
- Fazit 2: I would not recommend any kind of ungoverend self service relying completly on the idea of "With AI everybody can do everything now". This doesnt work at all in my experience and causes massive chaos and instability and is even very dangorous. With a proper plan you can create a paved road on which non technical people can develop much of the things data or software engineers had to do for them now. How much exactly depends on many facotors most noteably the exact technical skill of those people, the complexity of the task and so on. But my experienced showed how massively this can impact the speed at which the platform develops and the satisfaction in the team. 
- People can still opt out of developing themselves (and should be able to opt out!) in which case the data engineers can always take over or consult to just the amount so that people are ccomfortable again. But my experience has been that most people really enjjoy building things on their own - even if the onboarding is scary for some.
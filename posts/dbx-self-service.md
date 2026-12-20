| Date       | Target Audience                                     |
|------------|-----------------------------------------------------|
| 10.12.2026 | Technical decision makers working with Databricks   |

# Letting Non-Technical Teams Build on Databricks Without Losing Control
Databricks is used by a wide range of people with very different goals and technical skills. Whether you are a data engineer designing a complex governance model in Unity Catalog or a manager who just wants to find the right numbers, chances are that for a while now, the most important button in your Databricks UI has been the little sparkle icon in the top right corner that opens Genie Code.

Under the hood, Genie Code runs on the same kind of frontier models you probably use elsewhere, too. What sets it apart is not the model, but everything the platform gives it: tools, permissions and, above all, context. A coding agent in your IDE knows your application. Genie Code knows your business. It sees your tables and their lineage, your Unity Catalog metadata and permissions, your jobs, pipelines and their logs. In many companies, Databricks is where the data of almost every department ends up, and since the platform now also hosts applications (Databricks Apps) and operational databases (Lakebase), more and more of the software built on top of that data lives there, too. Genie Code can see all of it.

For an experienced engineer, this is convenient: in most other environments, you would spend a lot of effort collecting the right context and connecting your agent to half a dozen systems. For a non-technical person, it is a game changer. Knowing which context an agent needs to make good decisions is exactly the skill they usually lack, and on Databricks, the platform supplies it. A product owner without any engineering background can now go from an idea to a working pipeline and web app in an afternoon. And few engineering platforms have as many non-technical users as Databricks: analysts, controllers, product owners, managers. Put these together, and something that was hard to imagine only a few years ago suddenly becomes realistic on a large scale: business teams building their own data products and applications instead of waiting for a central engineering team. In this article, I call this *business-led development*.

But context only solves half of the problem. It helps the agent produce good results. It doesn't help a non-technical person judge whether those results are correct, secure and ready for production. That judgment still requires engineering expertise, and so does everything around it: running and monitoring the platform, governing access, optimizing workloads and advising the teams that build on it. 

Both things are true at once: AI has become powerful enough to let all of us work well beyond our own circle of competence and offers enormous potential for business-led development, but you can't simply let non-technical people develop with it as if they were engineers.

Someone still has to answer the questions that come after the demo:
- How do we ensure that the right people are notified ASAP when something breaks?
- Who notices that the app reads customer data it shouldn't?
- Is the App deployed safely, efficiently and only accessable by the intended users? Can any user see data they shouldn't?
- Who decides whether the four almost identical tables that three teams created for the same KPI are a problem at all?

Whether a central team or the business teams build on a platform, none of these questions are new. What is new is the scale. Successful business-led development multiplies the number of people creating things on the platform, but not the number of people used to answering these questions.

So the interesting question for us engineers is: how do we build an environment in which non-technical people can do as much as possible on their own, while we provide the guidance and guardrails that keep the platform secure, maintainable and free of chaos?

This is not a story about AI replacing engineers. It is a story about engineers changing what they build. Our most valuable output is less and less the pipelines we build ourselves, and more and more the environment in which others can build safely. That means permissions that make the right thing easy and the dangerous thing impossible, dev and prod environments that separate experimenting from operating, automated checks that catch what a non-engineer would never think to check, and a release process light enough that people actually use it. Platform teams call this a *paved road*: the easiest way to get something done should also be the right way.

Building that road is harder than it sounds, because "non-technical" is not one group. A manager who never wants to see a line of code, an analyst who writes SQL all day and a data scientist who is unfamiliar with Databricks all need different freedoms and different guardrails. And it's not only the people who differ, but also what they build. A pipeline that removes duplicates from a table, or a simple dashboard on public data, needs a different setup than an app with role-based access, transactional workflows and sensitive data. Some teams have a small budget and have to watch every cost, while others build applications that need to be available around the clock. One set of rules for everyone would be too strict for some and too loose for others.

This article is not a list of theoretical best practices. It is based on a real project in which we built such a paved road for multiple non technical teams on a large enterprise Databricks platform, and I will be honest about where it held up and where it didn't. 

**_Long story short: AI makes business-led development possible, with non-technical teams building their own software, and Databricks is a particularly good place for it: the platform hosts everything from the data to the application, which gives its AI assistant the context of your entire business. But engineers are not obsolete. Someone still has to judge what gets built and keep the shared platform secure and maintainable. Based on a real project, this article covers what business-led development offers, where its risks and limits lie, and how to set it up, govern it, onboard teams and organize around it._**

TODO: Some parts of this intro might already go too deep... doublecheck whether to move some of it in the respective chapters instead. Essentailly the Intro should simply state what the long story short part states with a bit more context and explanation.


## Where We Started
The company in this story is anonymized, but its setup will look familiar to anyone who has worked with Databricks in a large enterprise: one central data platform serving a large company with many data sources, domains and departments.

#### **The Business Side:**

The company's core business had nothing to do with IT. Most of its stakeholders and teams knew little about programming, data engineering or Databricks. Yet almost all of them had analytics or automation use cases that would have made sense to run on Databricks. Many departments still did their analytics in manual Excel work that was cumbersome, error-prone and didn't scale. Others had tried to vibe-code something on their own laptops, or had tried another tool in the company that didn't quite work for them. That last point is worth pausing on: **people will build things with AI one way or another. The only question is whether they do it somewhere you can see and govern it.**

Some departments heard about the possibility to use databricks and where excited to try it. Others didn't even know Databricks existed, or were reluctant to automate their work there. But senior management wanted the whole company to move its data and applications onto the platform, so they were asked to consider it anyway. 

#### **The Technical Side:**

Of course, a company like this also has technical departments:
- **Software engineers** built software mostly outside of Databricks. Some of their OLTP systems were among the sources Databricks ingested, and every now and then they needed data back from the platform.
- **ML and AI engineers** worked with Databricks more often, but in the end they were mostly regular consumers, just with more technical skills.
- **Platform and DevOps engineers** managed on-premises and cloud resources. Data engineers worked with them whenever networking or other topics touched the cloud provider Databricks was hosted on.
- **Data engineers** owned the Databricks platform. They maintained it, built on it and were responsible for the dev and prod environments in almost every respect.

#### **The Platform:**

There were two workspaces:
- **dev** served as both development and staging environment for the data engineering team. Nobody else really worked there.
- **prod** was like most production environments: nobody was supposed to work in it actively. The one exception: a few teams could create and edit dashboards on top of production data for their own use. This was the only self-service that existed at this point.

Each department had its own dev and prod catalog in Unity Catalog, and its own compute resources. Separate compute let us trace DBU costs back to each department and bill it for the costs its use cases caused.

Code reached the workspaces through a variant of Gitflow: merges into a `develop` branch were deployed to the dev workspace by CI/CD, and merges into `main` were deployed to prod.

#### **The Bottleneck:**

Apart from personal workspaces for experiments, data engineers were the only people writing code on the platform. The rule was simple: if you were not a data engineer and wanted something built on Databricks, you opened a ticket for the data engineering team, got in a pretty long line and waited until they built it for you.

**_Long story short: a large and growing number of stakeholders, most of them non-technical, were waiting for a very small team of data engineers to build, deploy, maintain and monitor their apps, dashboards and data products._**


## The Promise and the Risks of Business-Led Development
For a long time, the main way to keep up with growing demand on a data platform was to hire more data engineers. But large central data teams don't scale well. Communication overhead grows with every new hire, responsibilities blur, and a central team never knows a department's business as well as the department itself. The result is what we saw in the previous chapter: a long queue in front of a small team.

In 2019, Zhamak Dehghani proposed a different approach: the *data mesh*. Instead of one central team owning all data, each business domain owns the data it produces and offers it to the rest of the company as a product, with a clear owner, documentation and quality guarantees. A central platform team provides the infrastructure as a *self-serve data platform*, so the domains don't have to build it themselves. And governance is *federated*: the rules are agreed on centrally, but enforced automatically by the platform instead of by a central team that reviews everything.

Data mesh spreads the work across the company, but it doesn't remove the need for engineers. Each domain needs its own people who can build and run data products, so you still have to hire more engineers as the platform grows. These engineers first have to learn the business of their domain. Many smaller departments don't have enough work to justify a data engineer of their own. And the handoff between the people who know the business and the people who build doesn't disappear. It just gets shorter. Our company, by the way, had the data mesh structure on paper, with a catalog for each department, but not the people: one central team still built everything.

Data mesh's self-serve data platform already aims at the kind of independence this article is about: domain teams building and running their own data products without depending on a central team. But the approach in this article goes further. In the introduction, I called it *business-led development*: business teams building their own solutions with AI, on a platform governed by engineers. It is the opposite of the IT-led development from the previous chapter, where every request went through the data engineering team. And it goes beyond data mesh in three ways:
- **Who builds.** In data mesh, the people using the self-serve platform are still developers or engineers. In business-led development, the builder can be someone who has never written a line of code.
- **What gets built.** Data mesh is about analytical data products. On Databricks, business teams can also build dashboards, apps and ML tooling on the same platform as their data.
- **Who it's built for.** A data product in data mesh is built for others: the whole point is sharing data across domains. Much of what business teams build is for themselves: their own dashboards, apps and automations.

The last point matters more than it seems: data mesh is built around sharing data between domains, while business-led development is mostly about building for yourself. We will see later why that difference is so important.

So the central question is: does it still have to be a data professional in every domain, or can the business teams themselves, supported by AI, do most of the work?

#### **The Promise**

If the answer is "mostly yes", the gains are substantial:
- **Velocity.** The number of people who can build things grows with the number of business teams, not with the number of data engineers. Use cases that used to wait months in a queue can be built within days.
- **Lower costs per use case.** Not every new use case requires a new hire. The platform team grows much more slowly than the number of products on the platform.
- **The long tail gets built.** A central team has to prioritize, and small use cases, like the weekly Excel report of a single team, never make it to the top of the backlog. Each of them is small. Together, they add up to a lot of value.
- **Data engineers can focus more on what only they can do:** the platform itself, shared data products that many teams depend on, and pipelines that are too complex or too critical to leave to business teams.
- **Shadow IT moves into the light.** As we saw in the previous chapter, people will build things with AI one way or another. On a governed platform, their work gets access control, lineage, backups and monitoring. Done right, business-led development doesn't reduce control. It actually increases it!
- **Building the right thing.** The people closest to a business problem are often the ones best placed to solve it. When they build the solution themselves, the classic chain of "the customer wants X, the business analyst understands Y, the engineer builds Z" disappears. Requirements don't get lost in translation, and feedback loops are as short as they can get. At least for products of low to medium technical complexity, this often leads to better results than a perfectly engineered solution to a misunderstood problem. 

#### **The Risks**

None of this comes for free. Business-led development without guardrails is a bad idea, and these are the risks we have to manage:
- **Building for others.** The advantage of building the right thing only holds as long as a team builds for itself. As soon as another team is supposed to use the result, the builders are no longer solving their own problem. Now they are the ones who have to find out what the other team actually needs, and requirements can get lost in translation again. Gathering requirements, balancing the conflicting wishes of different stakeholders and building something that works for people with a different background are skills of their own. The more external stakeholders are involved, the more likely it is that an experienced engineering team is the better choice.
- **Security and data protection.** Teams usually want their app to work and rarely think about personal data. Without guardrails, sensitive data ends up in the wrong apps, apps get shared with the wrong people inside or even outside the company, credentials end up in code, and data flows to external APIs nobody approved. The faster things move, the more these checks have to happen automatically.
- **Wrong results that look right.** AI-generated code tends to look plausible, even when it isn't correct. If nobody on the team can verify the logic, decisions get made on wrong numbers, and nobody notices.
- **Operations and maintenance.** Who notices when a pipeline fails at night? Who fixes it when a source schema changes, or when the colleague who built the app leaves the company? A typical trap: resources created by hand in dev that the code silently depends on, and that don't exist in prod.
- **Responsibility the business teams underestimate.** Once their app runs in production, they own it. When it breaks on a Monday morning, they are the first ones who have to understand why, in code they didn't write themselves.
- **Dependencies between teams.** As long as a team builds for itself, the damage of a mistake stays within that team. As soon as department B builds on a table owned by department A, a small change in A can break B. The more dependencies there are, the riskier business-led development becomes.
- **Sprawl.** Duplicate tables and apps, orphaned datasets nobody uses anymore, CSV files uploaded into apps instead of proper tables, and after a while, nobody who knows what exists, who uses it and what it costs. Not every kind of duplication is a problem, though. More on that later.
- **Costs.** Apps and compute that run around the clock, inefficient queries, and the AI usage itself. Business-led development doesn't remove costs. It partly moves them from salaries to compute, and those costs need to be tracked, limited and optimized just as carefully.
- **A new bottleneck for the platform team.** Reviews, releases, onboarding and an endless stream of questions. If the process is designed badly, the bottleneck simply moves from building to reviewing. And data engineers are easily held responsible for apps they didn't build, for a business they don't know in detail.
- **Too many guardrails.** The last risk is the opposite of all the others. If developing on the platform is much more painful than in Excel or on a laptop, people go back there, and everything we gained by bringing shadow IT into the light is lost. The paved road from the introduction has to feel like one to the business teams, too. For us, getting teams to adopt the platform was one of the core goals, and trust me: that can be harder than it sounds.

Look at these risks together, and a pattern emerges: almost all of them grow with the complexity and criticality of what is being built. A wrong number in a team's weekly report is annoying. A wrong number in a pricing model, or an outage of an app a whole department depends on, is a real problem. So the more complex and business-critical a piece of software is, the less likely it is that business-led development is the right choice. That sounds obvious, but it is easy to forget once the first apps are a success.

**_Long story short: Business-led development takes the data mesh idea one step further. Instead of developers in every domain, the business teams build most of their solutions themselves with AI: not just data products, but also dashboards, apps and ML tooling, mostly for their own use. That promises faster delivery, lower costs per use case and, as long as teams build for themselves, solutions that fit the actual problem. But it also brings risks that grow with the complexity and criticality of what is being built: security gaps, wrong results that look right, sprawl, dependencies between teams, new responsibilities for the business teams and a new workload for the platform team. The goal is to manage these risks without making the platform so restrictive that people go back to Excel._**

Let's take a look at how we tried to manage these risks and step-by-step introduced this new approach...

## Step 1: The Sandbox
The first step towards business-led development was a third workspace: a sandbox where anyone could experiment with Databricks and Genie Code without supervision. It came with a few simple rules:
- **Limited budget.** Teams could request a few hundred dollars of budget for experiments and prototypes.
- **Wiped every week.** Everything in the workspace was deleted once a week. This kept costs down.
- **Minimal security.** Only the bare minimum of firewall and networking restrictions, which is why no production data was allowed.
- **No governance.** The platform team didn't manage what happened inside it.

That is a lot of freedom inside a small, safe box. And it worked: over time, non-technical teams got used to Databricks and Genie Code and built apps and dashboards they actually wanted to use. Which led straight to the next problem: a workspace that is wiped every week and holds no real data is no place to run them.

<!-- TODO: transition to step 2 -->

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
- For the conclusion: business-critical code should not be built business-led. AI-built software is often a black box *to the people who built it* (the code itself is readable for engineers). Fine for small automations and internal apps (limited damage, can simply be rebuilt), but the more critical the code, the more it needs someone who understands it well enough to take responsibility: fix it under pressure, change it safely, explain what it does. It's about responsibility, not stability. Pairs with the "Building for others" risk: two limits of business-led development = *who it's built for* and *how critical it is*.
- How we managed costs: your company strucutre devides how finely grained costs have to be cut. for us it was one bill per department. We solved this by simply giving each department its own compute since compute is what causes costs (but also doublecheck that this is a best practice... are there maybe other ways with tags or so?? are there edge cases where compute needs to be shared?? what then??)
- the four almost identical tables three teams created for the same KPI?: Make sure we discuss at some point this common issue (do we even care? what is the big harm? Sure there are edge cases for extremly expensive pipeliens and we can discuss those but most data is not massive and most pipelines are cheap to run, are they not? i still need to think about this but first intuition is that i prefer decoupled departments at the cost of some duplication - similar to the microservice idea: you gain decoupling at the cost of more duplication, if that makes sense)
- Who fixes the pipeline when the source schema changes? --> this hints at interdependence: What if department A needs data that department B owns... maye one rule should be that self service only happens in completly isolated environments. As soon as there are data or services that multiple teams depend on they need to be either managed by data engineers. Also check whether data contracts are woth mentioning here
- At some point talk about data contracts: what problems they solve, how exactly we worked with them, how you get non technical teams to work with them
- Problem mit Daniel: Kann nicht aus VSCode arbeiten wegen local restrictions (keine CLIs bedienbar, kein copiloit, ...) musss aus dbx arbeiten kann dann aber keine neuen dateien in seiner app erstellen weil er nur CAN EDIT hat. Er brächte CAN MANAGE um neue dateien erstellen zu können -> weirder worflow wo er in databricks edited und über local CI/CD pipeline neue files nach dbx pushen muss --> erst nochmal recherchieren ob ich mich da nicht nur blöd angestellt hab und es eigtl ne gute lösung gegeben hätte
- Fazit: For internal use self service is great: if you are the main user of your app you are a great developer. For external services we shoul dstill let professionals do the job! also with very high complexity tasks of course. But the reality is: the majority of products on databricks are simple dashboards, KPIs and visualizations for people inside the company. Most apps dont cause a company wide outage or million dollar schäden when they are down or contain a bug. There are these famouse studies about how most dashboardss are opened less than twice in their entire lifespan. When we let people build this stuff themselves the data engineers can focus again on the critical parts. 
- Fazit 2: I would not recommend any kind of ungoverend self service relying completly on the idea of "With AI everybody can do everything now". This doesnt work at all in my experience and causes massive chaos and instability and is even very dangorous. With a proper plan you can create a paved road on which non technical people can develop much of the things data or software engineers had to do for them now. How much exactly depends on many facotors most noteably the exact technical skill of those people, the complexity of the task and so on. But my experienced showed how massively this can impact the speed at which the platform develops and the satisfaction in the team. 
- People can still opt out of developing themselves (and should be able to opt out!) in which case the data engineers can always take over or consult to just the amount so that people are ccomfortable again. But my experience has been that most people really enjjoy building things on their own - even if the onboarding is scary for some.
- how to order catalog.schema.table in such an environment
- rule of thumb: as long as you build for yourself, you can self service is low risk and generally a good idea. The more dependencies to other departments you have the more critical it gets. Therefore i advocate for duplication if it leads to separation in most cases. Self service should therefore also be a concious choice for each project and not a general policy. AND the data engineering team should keep some sort of overview: which service currently exist, are they still being used and if yes by whom and what are their costs. Also data contracts for each self service products which you can use to identify overlap but more importantly sensitive information!
- Non technically people dont like to use git, create PRs, deal with failing CI, merge, ... and i understand it because i still rember how confusing git was when i first had to learn it! solution: either make a script for them that automates the staging, committing, pushing, pr creation or set up an agent who you provide with all the necessary information as a skill and let him do it for them. they just have to say "merge this onto develop" or "deploy this to develop" or "create and merge a PR to develop". 
- SOllten non technical teams CAN MANAGE oder CAN EDIT bekommen in ihrem persönlichen dev catalog? Erste intuition war: sie sollen in ihrem bereich frei sein. Und eins habe ich gesehen... sie dort mit CAN_EDIT einzuschränken ist ersrtmal nervig. Sie wollen dauernd neue Tabellen erstellen, dateien hochladen etc. und es kam zu genervten nachrichten warum das alles so viel mühseliger ist als in der sandbox umgebung. Aber ich glaube CAN Edit is best. In erster Linie verhindert es nämlich dass sie sachen auf prod deployen die auf händisch angelegte ressourcen dependen mit denen in dev entwickelt wurde. 
- Kommunikation schafft verständnis: Frustriertes Team weil sie nicht händisch ressourcen anlegen können in dev und es war ja in der sandboxing umgebung alles so viel leichter. Erklären: Ja es war leichter weil die sandboxing unsecure ist (firewalls - offensichtlich wichtig) und weil sonst folgendes passiert: ihr legt ressourcen in dev händisch an und schreibt code der darauf aufbaut; dann deployed ihr den scheinbar funktionierenden Code auf Prod und er failed weil er Abhängigkeiten hat die nicht im Repo liegen sondern die ihr händisch angelegt habt --> schafft verständnis und ich denke es ist nachvollziehbar, dass Leute deutlich besser mit Problemene/Hinbdernissen umgehen wenn sie verstehen wofür die gut sind
- Neu in der Beta: App Spaces: Was nehmen die uns nun ab was ich noch mühselig tun musste?? TL;DR App Spaces are governance boundaries so that non technical users can build apps without breaking governance.
- Cost-optimierung: händisches überwachen der uptime unbeliebt und fehleranfälltig. scheduling zu arbeitszeiten löst teil davon aber optimal war scale to zero wo applicable (cold start - erste request ist slow, only for small user groups because limited to one instance, no local state (alles muss persistiert werden), no http access logs, only for apps built with genie app builder - not classic databricks apps, was sie bei uns genutzt haben)
- truc based macht mehr sinn als git flow, weil sie dann nicht darauf achten müssen auf welchen branch sie ihre PRs machen etc -> weniger verwirrung. 
- Leute wollen dauern mit csv dateien arbeiten -> wie gehen wir damit um? Was ist der beste weg zu vermeiden, dass daten als csvs in der app leben? Warum ist das überhaupt wichtig zu vermeiden? (falls mir darauf keine gute ANtowr einfällt kann ich den punkt auch ändern oder löschen)
- Sandbox: weekly wipe has a second benefit besides cost: it makes sure nothing built there can quietly turn into production (shadow prod). Mention where the sandbox comes up, if it fits
- Auch bei Zielstellung klar machen: Viele Teams wollen gar nicht auf dbx (kennen es nicht oder wollen bei bekannter excel lösung bleiben). Wesentlicher teil der challenge bzw zentrale Zielstellung ist es also auch Stakeholder zu identifizieren, für die eine Migration nach dbx sinnvoll wäre, und sie davon zu überzeugen diesen Schritt auch gehen zu wollen! Daher ist es wichtig den Entwicklungsprozess möglichst unkompliziert und zugägnlich zu gestalten! Warum ist das ein ziel? Die Firma und Teams profitierne von technisch besseren LLösungen ABER eben auch um zu vermeiden dass unkontrollierte lokale AI Lösungen gebaut werden (vgl Gedanke der bereits formuliert wurde: people use AI whtehr you like it or not, so you might as well give them a controlled platform for it)
- When clustering non technical teams: dont cluster them only by technical ability but also whether they wanted to move to dbx or were forced to (makes a real difference!)
- Duplication vs. dependencies (use in the chapter on dependencies/duplication). Rule: **"Share the foundation, duplicate on top."** Business teams may build on shared data products owned by the platform team, but what one business team builds should never become another team's foundation. Above that shared foundation, duplication is usually the lesser evil. Dependencies only run in one direction: business teams consume, they never provide. Relation to data mesh: the two ideas complement each other: "data mesh for what teams share, business-led development for what teams build for themselves."
    - Why independence is the right default:
        1. Data mesh shares the idea: domain autonomy is one of its core goals. Domains should be able to change and release without coordinating with each other.
        2. Responsibility: providing something others depend on (stable schemas, backwards compatibility, communicating changes, fixing things fast when they break) is the hardest job in data engineering. Building only for yourself removes all of that, and non-technical teams shouldn't carry it.
        3. Duplication is cheap and reversible: most tables are small and most pipelines are cheap to run. Duplication is easy to clean up later, coupling isn't. Go proverb (Rob Pike): "A little copying is better than a little dependency."
    - Where the rule has limits:
        1. Data mesh gets independence through clear interfaces (data products with contracts), not through copies. Same goal, different means: contracts for engineers, duplication for non-technical teams who shouldn't have to maintain contracts.
        2. Don't duplicate source ingestion: three teams pulling from the same ERP or API aren't decoupled, they are each coupled to the source without anyone coordinating (3x load on the source, 3x credentials, 3x breakage when it changes). The source layer should be shared and owned by engineers.
        3. Don't duplicate business definitions: three versions of "revenue" cost trust when they meet in the same management meeting. Duplicate pipelines, not definitions (e.g. metric views in Unity Catalog).
        4. Avoid copies of personal data: every copy has to be secured, masked, audited and, under GDPR's right to erasure, found and deleted.
        5. Dependencies creep in silently: team B's Genie Code finds team A's table and builds on it, and A has a consumer it doesn't know about. Independence has to be enforced through permissions or at least made visible through lineage. Ties back to the intro: the context that makes Genie Code powerful also connects teams that were meant to stay separate.


- How do we ensure that the right people are notified ASAP when something breaks? Wichtiger punkt! Denn die business teams monitoren ihre apps nicht ständig und ihre pipelines. Gleichzeitig sollen sie ja die verantwortung tragen. -> email alerts etc einrichten!! 
- They dont just need a paved road for development, but also for ownership/runnign the app
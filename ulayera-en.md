# Ulises Layera
## Senior software engineer | Java, Node.js and TypeScript, React and Angular, AWS

Santiago, Chile | +56 9 9290 3053 | [ulayera@gmail.com](mailto:ulayera@gmail.com) | [LinkedIn](https://linkedin.com/in/ulayera) | [GitHub](https://github.com/ulayera) | [ulayera.github.io](https://ulayera.github.io)

### Profile

Senior software engineer with 13 years building and maintaining production systems for banking, healthcare, media planning and telecom. Full stack in practice: React and Angular front ends on top of Java (Spring Boot, Quarkus) and Node.js services, with PostgreSQL, MySQL, Oracle and Redshift underneath. Designs and leads features end to end, from data model through APIs to the UI people use. Works remotely and asynchronously, and codes daily with AI agents (Claude Code, Codex, OpenCode, OpenSpec) under a spec-driven workflow where he reviews and validates everything they produce.

### Technical skills

- Backend: Java through 21, Spring Boot, Spring MVC, Quarkus, Node.js, TypeScript, REST APIs, event-driven systems.
- Frontend: React, Angular (2 through current), AngularJS, JavaScript, TypeScript; reusable components, design systems, responsive and accessible interfaces.
- Data: PostgreSQL, MySQL, Oracle 11g, MongoDB, DocumentDB, Redshift; schema design, Liquibase migrations, index tuning, batch and event processing.
- AWS: SQS, SNS, Lambda, ECS, EKS, S3, API Gateway, CloudWatch, RDS, Spot compute; Terraform, Ansible, Docker, GitLab CI/CD, Atlassian CI/CD.
- Testing: JUnit, Mockito, TestCafe, JMeter; automated testing integrated with CI.
- AI tooling: Claude Code, Codex, OpenCode, OpenSpec (spec-driven development), LiteLLM, Cursor; agent-assisted implementation and investigation with human validation.

### Experience

#### Senior Backend Engineer | Logicea
May 2023-present

- Builds and maintains microservices in Spring Boot and Quarkus for a media-planning platform and a hotel revenue-management system, integrating external systems for media-plan imports and advertising-play statistics.
- Designed a hotel-data ETL from scratch: hundreds of thousands of records every two hours into Redshift on cheap Spot capacity, with SQS producer/consumer events, EKS/ECS workers, S3 backups, re-ingestion and lockfiles so two workers never process the same task.
- Investigated mismatches between ingested hotel data and the provider's statistics API using agent-assisted analysis over Redshift, and derived the provider's undocumented business rules; calculated revenue and occupancy matched provider statistics across the validation dataset.
- Works asynchronously with low timezone overlap with the rest of the team; tunes indexes and restructures complex report queries.

#### Senior Software Engineer | NewFire Global
January 2023-May 2023

- Maintained an event-driven healthcare integration platform on Lambda, SQS, SNS and DocumentDB; added integration processing behind API Gateway with validation layers for third-party data.
- Provisioned a CloudWatch-triggered Lambda with Terraform; built automated testing tools wired into GitLab CI/CD and TestCafe pipelines.

<div style="break-before: page;"></div>

#### Senior Software Engineer | Thoughtworks
August 2022-December 2022

- Built reusable design-system components following Atomic Design principles, and adapted an internal Rails/React time-off platform so its country-specific workflow also worked for a second country.

#### Senior Software Engineer | Modernizing Medicine
August 2018-August 2022

- Delivered patient-portal features in Angular and Spring, and with one coworker led the incremental migration of a Struts/JSP application to Angular, where new components had to coexist with unmigrated views and old AngularJS; owned design, backlog and code reviews.
- Independently delivered WebRTC and Amazon Kinesis telemedicine visits during COVID-19 lockdowns, including doctor and patient video UI, and stabilized the feature through successive releases.
- Built a Spring Boot server-to-server integration secured with pre-shared x509 certificates plus S3 file transfer; improved AWS infrastructure with Terraform and Ansible in an SRE capacity.

#### Full Stack Software Engineer | Banco Estado
May 2018-July 2018

- Built the Node.js backend and Angular frontend features for a mobile-payments application on MongoDB, with caching for frequently accessed bill-payment data.

#### Full-Stack Developer | Banco de Chile
August 2017-January 2018

- Led development with junior developers of a product-pack sales and provisioning backoffice: packs provision on an all-or-nothing basis, extensible through the Command pattern; Spring MVC, AngularJS, Oracle 11g; mentored juniors on SOLID and design patterns.

#### Software Engineer | Banco de Chile
November 2014-May 2017

- Designed and led the bank-transfer feature for the bank's new website across data model, backend and UI, and coordinated with the mobile team so the same APIs powered the mobile app. Held junior Scrum Master responsibilities.

#### Earlier experience

Cocha, Senior Developer (Feb-May 2018): Node.js and Angular. Entel (2012-2014): EJB/JPA/Spring sales platforms, Oracle SOA/BPM training and enterprise Java development. GTD Manquehue (2013), Universidad Central de Chile, TIChile (2010-2013): workflow, web and university systems.

### Education and credentials

BSc Computer Science, Universidad Central de Chile. Oracle Certified Professional, Java SE Programmer. Certified Scrum Master, Scrum Alliance. English C1, Spanish native.

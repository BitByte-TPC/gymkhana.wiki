# Gymkhana: A 1000 Feet View
**Author**: [Saket Patel](https://github.com/samy-33)  
**Reviewers**: [Priyansh Garg](https://github.com/garg3133)  
**Status**: **_Draft_** | In Review | Approved
***

Students of IIITDM Jabalpur are highly skilled and they deserve to showcase that they are. This project aims to achieve two goals:
  * Building an industry grade product to simplify gymkhana activities
  * Providing opportunity to beginners as well as experienced developers in the institute to learn and apply best software engineering practices

Above two goals will act as the North Star for all the steps that will be taken henceforth. This wiki contains the features and high level architecture of the product and will go through multiple iterations as we develop features.

Let's talk about how we are going to achieve the goals mentioned above.

## How to build industry grade product
To understand the how to build an industry grade product, we need to define what an industry grade product is. A product is called industry grade when it solves a problem in a pragmatic way, provides a smooth and intuitive user experience along with being highly reliable, available and efficient.

To build the product which conforms to the above mentioned characteristics, we will choose technology that has been time-tested on similar products and processes used in the industry.

## How to provide opportunities to students
There is not doubt in taking this sub-goal as the most important aspect of this project. Ultimately, this product is going to help students themselves.

For this project to be beginner friendly:
* Documentation that is painfully clear  
* Tasks should be self-descriptive and easy to work on

For more experienced students, we are looking at 
* Taking ownership of a feature/sub-feature
* Taking responsibility to breakdown features into smaller easy to do tasks and delegate them to the beginners

This subsection will be updated as we go on.

## Features
The following list of features will get updated as we research and get feedback from the users.  
* Authentication
* Landing Page for each club
* Student profile
* Event management
* Notification to the users

## Technology
* **WebServer**: [Nginx](https://www.nginx.com/) to serve static UI files and act as a reverse-proxy for the API
* **FrontEnd:** Single Page Application using [React](https://reactjs.org/)([TypeScript](https://www.typescriptlang.org/))
* **API:** [Django Rest Framework](https://www.django-rest-framework.org/) for the API ([Python](https://www.python.org/))
* **DataStore:** [PostgreSQL](https://www.postgresql.org/) for the datastore (SQL)
* **PullRequest validation:** [Github Actions](https://github.com/features/actions) to do automated PR validation by running tests and linter
* **Deployment Automation:** [Jenkins](https://www.jenkins.io/) to automate deployment of the application
* **Version Control and Hosting:** [Git](https://git-scm.com/) for Source Code Management and [Github](https://github.com) for hosting

This stack will be updated as we add more components.

## Development Guidelines
This section contains a list of standards to be followed while developing the product.
* TypeScript: [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html)
* Python: [Python PEP 8](https://peps.python.org/pep-0008/) and [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)
  * In case of conflict, PEP8 will be considered the standard.
* API development: [Google API Improvement Proposals](https://google.aip.dev/)
* Testing: We will try to conform to the [Google Testing Guidelines](https://testing.googleblog.com/)
  * This is not a hard requirement though.
The AOP paradigm is not a substitute for object oriented but a complementary means. In all the literature We have been able to find, this paradigm is more or less focused on the technical aspects of an application and less on functional requirements or in the context of software reuse.

Why talk about software reuse?
When you are a software publisher, your application is intended for targets. For example, an ERP supplier has developed its ERP system for specific business domains. The larger the number of domains, the more the software can be sold. An application can schematically be projected on two axes: the vertical axis which identifies the functionalities covered for a defined domain and the horizontal axis representing the different domains that the software could addresses.
 
![aspecdn customizer](https://user-images.githubusercontent.com/80349691/230591842-5a796f3f-d6e9-4171-985c-f05e05706b37.png)


A vertical application will adequately cover the requirements of a particular domain and hardly the other areas. A horizontal application will partially cover the requirements of different areas and certainly not as well as a vertical application.

Another constraint with the previous constraint has to be added: the organization of a company. Each company is unique. An application is only a tool and must not impose an organization or processes that are not compatible to an organization. Two companies in a same business are not organized in a same way. You can compare that to a soccer team. Each team has its own way of playing that always depends on the players who compose it with their strengths and weaknesses.

Regarding this, trying to cover all these requirements is not realistic because:
•	Some requirements may be contradictory depending on the area
•	Trying to fit all requirements into one application will make it too complex to design, implement and test.

The facts we have stated here are also to be taken into account if one is in a multi-tenant Saas configuration where several companies or organizations use the same software but with different requirements in some cases.

But why talking about it here. Simply because AspectDN was designed to be able to customize an application without altering the base application and allowing reuse by:
•	By gluing certain components or other external applications with our application.
•	Customizing the application according to specific needs ( <a href="https://github.com/tfreyburger/aspectDN/wiki/Tutorial-2-:-add-new-functionalities-to-an-existing-.net-application" title="Tutorial 02">Add new functionalities to an existing .net application</a> )

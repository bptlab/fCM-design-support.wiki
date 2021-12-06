This wiki provides an overview of the [general characteristics of fragment-based Case Management (fCM)](https://github.com/bptlab/fCM-design-support/wiki/General-Characteristics-of-fCM) and lists concrete guidelines that support and simplify modeling with this approach. 
For a given business process, this allows designers to first check whether fCM is a suitable modeling language for the process. If this is the case, the guidelines provide assistance for modeling in the form of suggestions. Furthermore, they can be used as a basis for a modeling tool and can be checked automatically. The guidelines thus summarize what constitutes a correct fCM model.

You can find the guidelines and characteristics on the right, each being explained on a separate wiki page. 

# Guidelines' Structure
The guidelines were developed in order to support designers who are already familiar with the domain of business process modeling but lack knowledge/understanding of fCM. Users without any previous experience with modeling or business processes will only be able to use these guidelines to a limited extent.
Based on the general structure of fCM, the Guidelines are grouped by Guidelines for [Fragments](https://github.com/bptlab/fCM-design-support/wiki/Fragments), [Objects Lifecylce (OLC)](https://github.com/bptlab/fCM-design-support/wiki/Object-Lifecycle-(OLC)), [Data Model](https://github.com/bptlab/fCM-design-support/wiki/Data-Model), [Goal State](https://github.com/bptlab/fCM-design-support/wiki/Goal-State), and [Consistency](https://github.com/bptlab/fCM-design-support/wiki/Consistency).
The first four categories represent the four artifacts of fCM and the fifth category represents suggestions for cross-artifact modeling, i.e., dependencies between, for example, OLC and the fragments. 
This grouping supports the designer in every way of modeling. It does not matter whether modeling is based on a process-first approach or other methodologies (cf. [Hewelt et al., 2018]). This preserves the flexibility of the user.

In general, a guideline consists of three _required_ components (ID, Name and Description) and three _optional_ components (Example, Motivation and References). This framework is based on the work of [Corradini et al.](https://github.com/bptlab/fCM-design-support/wiki#references) who presented modeling guidelines for BPMN. The closeness of fCM to BPMN motivated to adopt some suggestions and extend the framework in other parts.
* **ID**: A combination of a letter (first letter of the artifact) and a number uniquely identifies a guideline. For example, "F1" for the first guideline for fragments. This is only for easier assignment. 
* **Name:** A short, concise name for the guideline that briefly tells the designer what it contains.
* **Description:** This explanation describes the guideline and its content in more detail.
* **Example:** It is used to visualize the content of the guideline and make it easier to understand. The examples are all based on the Use Case XYZ. However, it is not always possible to provide an helpful example, so this component is optional.
* **Motivation:** Some guidelines cannot be derived directly from fCM, because the modeling approach often allows several ways to model a situation. However, based on the context and content of the process, one option should be preferred. The rationale for this is provided in this component.
* **References:** A list of literature for further information. This includes sources that have led to the theoretical foundation and formulation of the guideline.

# Related Work
The modeling of business processes can be essentially simplified by so-called guidelines. Furthermore, they support the designer especially in the consistency(???) with the modeling rules and thus maintain and improve the correctness and quality of the model [Mendling]. For these reasons, this topic has been an important issue for years. 
While Mendling focuses only on seven guidelines that are independent of the modeling language, Alvadira has addressed a more comprehensive list for Business Process Model and Notation (BPMN).
Corradini et al. introduced a very structured approach and defined a Guideline by an ID, a name, an example and references. Furthermore, the authors emphasize the necessity of guidelines with regard to an automated verification of models with the help of a tool.
XYZ chooses an approach to define guidelines based on common problems encountered in BPMN models and formulate solutions for them.

With regard to fCM, such guidelines are missing. Although several works compile the way of modeling in an abstract piecewise way (Steohan, HEwelt, ...), a compact and easy to understand overview is missing. Our work provides this overview of guidelines, which serve as a foundation for the design support tool we are developing. For the specification of the guidelines we take Corradini as a basis and extend the components with a motivation []. 

% Inhaltlich gibt es überschneidungen mit Corradini im Fragment Teil. Und die anderen xyz............????????


# References
Corradini, F., Ferrari, A., Fornari, F., Gnesi, S., Polini, A., Re, B., & Spagnolo, G. O. (2018). A guidelines framework for understandable BPMN models. Data & Knowledge Engineering, 113, 129-154.  
Hewelt, M., Wolff, F., Mandal, S., Pufahl, L., & Weske, M. (2018). Towards a methodology for case model elicitation. In *Enterprise, Business-Process and Information Systems Modeling* (pp. 181-195). Springer, Cham.

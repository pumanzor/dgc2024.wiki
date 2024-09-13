## Modelos de Seguridad
_(ambito militar)_

Intro.

USAF computer security Problem

Este es el informe final del Panel de Estudio de Planificación de Tecnología de Seguridad Informática de la USAF. Se encargó al Panel desarrollar un Plan integral de Investigación y Desarrollo que conduzca a la satisfacción de los requisitos de uso abierto, multiusuario y recursos.

Sistemas informáticos compartidos que procesan varios niveles de información clasificada y no clasificada simultáneamente desde terminales en áreas seguras y no seguras. El principal problema de seguridad informática de la USAF surge del hecho de que existe una necesidad urgente de proporcionar el uso compartido de sistemas informáticos entre una población de usuarios que no está autorizada de manera uniforme tanto por razones de necesidad operativa como de economía. Los sistemas disponibles actualmente no pueden proporcionar el nivel de protección necesario para este tipo de uso y los diseños no son certificables. Este informe presenta un plan de investigación y desarrollo para guiar el trabajo que conduzca al logro de sistemas informáticos multinivel seguros para la Fuerza Aérea.


## Bell-Lapudula

**Access Control at Different Abstractions**

* Using principals
– Determines which principals (user accounts) can access what documents

* Using subjects
– Determines which subjects (processes) can access what resources
– This is where BLP focuses on

**Multi-Level Security (MLS)**

 There are security classifications or security levels

- Users/principals/subjects have security clearances
- Objects have security classifications

 Example of security levels
- Top Secret
- Secret
- Confidential
- Unclassified

* In this case Top Secret > Secret > Confidential > Unclassified

* Security goal (confidentiality): ensures that information do not flow to those not cleared for that level

**Multi-level Security (MLS)**

The capability of a computer system to carry information with different sensitivities (i.e. classified information at different security levels), permit simultaneous access by users with different security clearances and needs-to-know,
and prevent users from obtaining access to information for which they lack authorization.

Discretionary access control fails to achieve MLS:

* Typically use Mandatory Access Control
* Primary Security Goal: Confidentiality

**Mandatory Access Control**

Mandatory access controls (MAC) restrict the access of subjects to objects based on a system-wide policy

* denying users full control over the access to resources that they create. The system security policy (as set by the administrator) entirely determines the access rights granted.

**Bell-LaPadula Model: A MAC Model for Achieving Multi-level Security**

* Introduce in 1973
* Air Force was concerned with security in time-sharing systems
* Many OS bugs
* Accidental misuse
Main Objective:

* Enable one to formally show that a computer system can securely process classified information

**The BLP Security Model**

A computer system is modeled as a state-transition system
- There is a set of subjects; some are designated as trusted.
- Each state has objects, an access matrix, and the current access information.
- There are state transition rules describing how a system can go from one state to another
- Each subject s has a maximal sec level Lm(s), and a current sec level Lc(s)
- Each object has a classification level

Elements of the BLP Model

![BLP model](https://github.com/pumanzor/ssec2024/blob/main/files/figura1_bell.png)

A state is secure if it satisfies
- Simple Security Condition (no read up):
- S can read O iff Lm(S) ≥ L(O)
- The Star Property (no write down): for any S that is not trusted
- S can read O iff Lc(S) ≥ L(O)
- S can write O iff Lc(S) ≤ L(O)
`(no read up) (no write down)`
- Discretionary-security property
- every access is allowed by the access matrix
- A system is secure if and only if every reachable state is secure.


---
## BiBA

Biba Integrity Model

* The Biba integrity model was published in 1977 at the Mitre Corporation, one year after the Bell La-
Padula model was published 1976.

* The primary motivation for creating this model is the inability of the Bell-LaPadula model to deal with integrity of data.

* The Biba model addresses the problem with the star property of the Bell-LaPadula model, which does not restrict a subject from writing to a more trusted object.


Integrity policies prohibit the corruption of ‘clean’ high level entities by ‘dirty’ low level entities.

* Clean and dirty shorthand for high integrity and low integrity.
* Concrete meaning of integrity levels is application dependent.

 Biba model: state machine model similar to BLP; no single 

Integrity Levels
* Integrity levels are defined by labels, consisting of two parts:
- a classification
- a set of categories
* Integrity levels are given to the subjects and objects in the system

* Integrity labels tell the degree of confidence that may be placed in the data high-level integrity policy.

**Subjects and Objects (Recap BLP)**

* Like other models, the Biba model supports the access control of both subjects and objects.

_- Subjects are the active elements in the system that can access information (processes acting on behalf of the users)._
_- Objects are the passive system elements for which access can be requested (files, programs, etc.)_

* Each subject and object in the Biba model will have a integrity level associated with it


## Access Modes

* The Biba model consists of the following access modes:

1. Modify: the modify right allows a subject to write to an object. This mode is similar to the write mode in other models.
2. Observe: the observe right allows a subject to read an object. This command is synonyms with the read command of most other models.
3. Invoke: the invoke right allows a subject to communicate with another subject.
4. Execute: the execute right allows a subject to execute an object. The command essentially allows a subject to execute a program which is the object.


![biba1](https://github.com/pumanzor/ssec2024/blob/main/files/biba1.png)


![biba2](https://github.com/pumanzor/ssec2024/blob/main/files/biba2.png)
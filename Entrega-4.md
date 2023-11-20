## **1. Project requirements**

![image](https://github.com/jovillarrealm/Medetrics/assets/74745343/e15dfb10-29e1-4a39-a4a8-40cfb0ac2a9b)
![image](https://github.com/jovillarrealm/Medetrics/assets/74745343/8c4f463a-f7a5-4f6f-834d-4fc9e5409116)


## **2. Poster**

![image](https://github.com/jovillarrealm/Medetrics/assets/74745343/2f5cb36f-e905-4690-8317-dbf994bd7616)

## **3. System design**

### **3.1. Logic view**

![Diagramas e4 - Página 2](https://github.com/jovillarrealm/Medetrics/assets/88699002/e9ab482c-bbd1-4456-a7ec-bcf4d622ffc8)

### **3.2. Data Model**
![image](https://github.com/jovillarrealm/Medetrics/assets/103373071/36ed58f1-70c6-4ace-bea2-fa6ecbb324b8)


#### **3.2.1 Data Dictionary**
Reports:
* Reportid](int): Unique identification of the report.
* ID(int): Is the identification variable to relate the report with a user.
* Disease(String): Is the variable that identify the disease that the patient suffers.
* Reportdate(Date): Date the report has made.
* Place of diagnosis(String): This variable tell us where the report has made(hospital, house, medic center).
* Diagnosis date(Date): Date of diagnosis.
* Date of onset of symptoms (Date): Tell us when the symptoms started.
* Patient sex(String): Give the option of female or male.
* Patient age(int): Tell us the age of the patient.
* Stratum: Social Stratum of the patient.
* Municipality(String): Municipality where the patient is.
* neighborhood(String): Neighborhood where the patient is.

Users:
* ID(int):Unique identification of the user.
* Name(String): Name of the user.
* Age(Int): Age of the user.
* email(String): Email of the user used as login username.
* password(String): Password of user account as a verification method.
* RUPS(int): A variable that ensures that the user is a healthcare worker.



### **3.3. implementation Diagram**
![image](https://github.com/jovillarrealm/Medetrics/assets/74745343/8266c834-9a3b-47e1-9d2e-2eeb8295ab30)


### **3.4. Deployment Diagram** 
![image](https://github.com/jovillarrealm/Medetrics/assets/103373071/746cf926-da36-45f4-a1d0-d02c68dc6630)

## **4. Usability analysis**

![image](https://github.com/jovillarrealm/Medetrics/assets/103373071/dced8710-f3e3-4bce-ba95-8237a449ffee)


## **5. Future work**

To further enhance this app, functionalities such as:

* Expanded Communication with External Databases broadening the communication with external databases to access a wider range of data for analysis and reporting purposes.
Generating Predictive Statistics on Disease Progression:

* Predictive analysis to anticipate and prepare for contingencies based on the evolving trends of diseases.
Notifications and Alerts for Critical Disease Conditions:

* Incorporating a system for notifying and alerting critical disease conditions to ensure timely actions.

* Inclusion of Sources of Contagion for Reporting adding features to report and track sources of contagion for a more comprehensive understanding of disease spread.

* Customizable Data Visualization Tools for Users tools that empower users to personalize data visualization according to their specific needs.

* Include a section about disease treatments and symptoms within the application.

 
## **6. Repository** 

A continuación están las librerías en un requirements.txt

### requirements.txt
```yaml
asgiref==3.7.2
attrs==23.1.0
certifi==2023.7.22
charset-normalizer==3.2.0
click==8.1.7
click-plugins==1.1.1
cligj==0.7.2
colorama==0.4.6
Django==4.2.6
djangorestframework==3.14.0
dnspython==2.4.2
Fiona==1.9.4.post1
idna==3.4
numpy==1.26.0
packaging==23.2
pandas==2.1.1
patsy==0.5.3
Pillow==10.0.0
plotly==5.17.0
pyarrow==13.0.0
pymongo==4.5.0
pyproj==3.6.1
python-dateutil==2.8.2
pytz==2023.3.post1
requests==2.31.0
scipy==1.11.3
shapely==2.0.1
six==1.16.0
sodapy==2.2.0
sqlparse==0.4.4
statsmodels==0.14.0
tenacity==8.2.3
tzdata==2023.3
urllib3==2.0.5
```
y basta con correr desde el directorio principal `python manage.py runserver` en windows o `python3 manage.py runserver` en ubuntu.

## **7. Video**
View video [here](https://youtu.be/UE7z2UegiBQ)

## **8. Project management**

### **8.1 backlog**
Ver el sitio del proyecto [aquí](https://github.com/users/jovillarrealm/projects/1).

### **8.2 Weekly meetings**
Ver tracking semana a semana por miembro [aquí](https://github.com/jovillarrealm/Medetrics/wiki/Reuniones)

### **8.3 Retrospective**
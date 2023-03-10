![изображение](https://user-images.githubusercontent.com/127511323/224337870-7f53771a-ebd9-4152-9ca0-c288dcd03bdc.png)
![изображение](https://user-images.githubusercontent.com/127511323/224337914-8d0b1ff0-e930-44b9-a508-c750f3f9c156.png)
![изображение](https://user-images.githubusercontent.com/127511323/224337945-b61436a2-20d2-45f9-9b6e-678e22221ed9.png)
Backend API has next :

email
EmployeesService
LayoutService
ConfirmationTokenService
RegistrationService

Backend API has next controllers (endpoints):

Home
Registration
Layout
Employees
Items
Reports

Fronend API has next services:

authentication.service
auth-guard.service
dashboard.service
employees.service
layout.service

Fronend API has next components:

admin
employees
add-employee
footer
header
home
items
login
logout
reports

Integration between BACK and FRONT:

each controller on backend side returns a custome Reponse entity:
Response has inside a generic field 'data' where service put the answer form DB. Usually it a singletonMap with key and value;
Frontend when get a data using HttpClient receive a response which returns and Observable.
CustomeResponse is an interface which contains field 'data' with different types of arrays of different object: data:{locations?: Location [], location?: Location,employees?: Employee [], employee?: Employee,items?: Item [], item?: Item}
Every component.html usnig ngModel or *ngFor can operate with data from that CustomeResponse.

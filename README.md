# ShiftPay · Full-Stack FinTech Case Study

ShiftPay is a cross-platform application for restaurant scheduling and pay-on-demand. The **Seneca Polytechnic Applied Research and CPOS** collaboration explored how restaurants could manage shifts and invoices while giving employees more flexibility to access earned wages and tips. [CPOS official website](https://cpos.com/)

**Software Developer and Research Assistant (part-time)** · August to October 2024

**Platforms** · Web, iOS, and Android

## My full-stack contributions

- **Cross-platform frontend.** Built Flutter and Dart interfaces for web and mobile and connected client workflows to backend services.
- **API and data integration.** Integrated REST APIs and MongoDB-backed data flows across the client and backend components.
- **Payment integration and QA.** Integrated Zum Rails payment functionality and tested application workflows across platforms.

<p align="center">
  <img src="https://github.com/user-attachments/assets/34224110-9843-41ab-acb7-86878192bc8f" alt="ShiftPay application overview" width="72%">
</p>

## Project background

As more customers paid by card, restaurants had less cash on hand to distribute tips at the end of a shift. CPOS and Seneca Applied Research explored a digital workflow that would let employers manage shifts and invoices and give employees more flexibility over when they received earned pay and tips.

The team built a web application with separate employer and employee experiences, then adapted it for mobile devices. Seneca reported that the app had been tested on phones and that CPOS planned restaurant trials. [Seneca Polytechnic project coverage](https://www.senecapolytechnic.ca/news-and-events/seneca-news/research-aims-to-bring-pay-on-demand-to-restaurant-employees.html)

## Scheduling and payment workflows

ShiftPay supported restaurant scheduling and explored on-demand access to earned wages and tips. The diagram shows how the app, REST APIs, backend services, and payment provider fit into those two workflows.

![ShiftPay workflows. Scheduling runs from the Flutter client through the REST API to the ShiftPay backend. Employer payment requests continue through the backend to Zum Rails.](assets/shiftpay-workflows.svg)

The payment path shows the integration at a high level. Seneca's project coverage describes daily wages and tips as a product goal. [Seneca Polytechnic project coverage](https://www.senecapolytechnic.ca/news-and-events/seneca-news/research-aims-to-bring-pay-on-demand-to-restaurant-employees.html)

## Application workflows

| User | Workflow |
| --- | --- |
| Employers | Manage staff schedules and track expenses and invoices. The project also explored daily wage and tip payouts. |
| Employees | View scheduled shifts and request shift swaps. The pay-on-demand concept focused on giving employees more flexibility over when they could access earned pay. |

### Web sign-up and login

Employers and employees used dedicated app experiences. This screen shows the web entry point for account access.

![ShiftPay web sign-up and login screen](https://github.com/user-attachments/assets/7c4c399a-c976-48e3-8d80-a151704e98e2)

### Employer expense management

![ShiftPay employer expense management screen](https://github.com/user-attachments/assets/4e4bd007-8123-4c5e-90e7-00c4d9f3cb9f)

### Employer shift scheduling

![ShiftPay employer screen for managing staff shifts](https://github.com/user-attachments/assets/c7545cef-aff6-4ad9-aef2-81ed879aea14)

### Employee shift swaps

![ShiftPay employee screen for swapping a shift](https://github.com/user-attachments/assets/3de4a03e-9a46-459b-9321-9f7d1884546e)

## Technology stack

| Area | Technologies | Project context |
| --- | --- | --- |
| Application clients | Flutter, Dart | Employer and employee experiences across web, iOS, and Android |
| Backend and data | Node.js, REST APIs, MongoDB, Firebase | Server-side services and application data |
| Payments | Zum Rails | Payment technology used in the project |
| Design and delivery | Figma, GitLab, Apple TestFlight | Interface design, source control, and iOS test distribution |

## Mobile screenshots

### iPhone

<p align="center">
  <img src="https://github.com/user-attachments/assets/382edbdd-7926-4a2f-bfd0-1627cc092504" alt="ShiftPay iPhone preview 1" width="48%">
  <img src="https://github.com/user-attachments/assets/7aa2b953-c372-4368-a932-9e85bc76d3ab" alt="ShiftPay iPhone preview 2" width="48%">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/e399101b-9e51-4679-b5c7-1be5d11031b3" alt="ShiftPay iPhone screen 1" width="30%">
  <img src="https://github.com/user-attachments/assets/4ac6a577-ec24-4f71-bab8-bb103a8d5590" alt="ShiftPay iPhone screen 2" width="30%">
  <img src="https://github.com/user-attachments/assets/8b8d3121-d621-4a37-af49-4359aaa78315" alt="ShiftPay iPhone screen 3" width="30%">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/b8574171-2bd1-43b8-804f-c1ee3a36ecf7" alt="ShiftPay iPhone screen 4" width="30%">
  <img src="https://github.com/user-attachments/assets/5aed20e7-0aee-4ca6-a95c-9110fd7a0cea" alt="ShiftPay iPhone screen 5" width="30%">
  <img src="https://github.com/user-attachments/assets/a3f07ed8-04bc-4f7a-9210-066aaffde47b" alt="ShiftPay iPhone screen 6" width="30%">
</p>

### iPad

<p align="center">
  <img src="https://github.com/user-attachments/assets/2c449adc-68d2-43bf-845f-2951cb53f530" alt="ShiftPay iPad layout" width="72%">
</p>

### Android

<p align="center">
  <img src="https://github.com/user-attachments/assets/32ab921b-197b-4389-be68-ebb31cba0532" alt="ShiftPay Android screen 1" width="30%">
  <img src="https://github.com/user-attachments/assets/6a9a3c6b-f4b8-476f-879e-64a4df68c218" alt="ShiftPay Android screen 2" width="30%">
  <img src="https://github.com/user-attachments/assets/3ffe8a98-378d-425c-bc34-ff1cc86098df" alt="ShiftPay Android screen 3" width="30%">
</p>

## Attribution and rights

ShiftPay was developed through a collaboration between CPOS Inc. and Seneca Polytechnic Applied Research. All rights in CPOS-owned ShiftPay software, product materials, and branding remain with CPOS Inc. Rights in other project materials remain with their respective rights holders. The screenshots document the project as it appeared during development. [CPOS official website](https://cpos.com/) · [Seneca project coverage](https://www.senecapolytechnic.ca/news-and-events/seneca-news/research-aims-to-bring-pay-on-demand-to-restaurant-employees.html)

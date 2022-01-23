# Flow of Jobjab
> เว็บแอปพลิเคชัน Jobjab เกิดจากการ brainstorm ที่ได้มาซึ่ง painpoint หาที่ฝึกงานไม่ได้ เพราะปัจจุบัน การประกาศหางานมีลักษณะเป็นแบบกระจายไปตามเว็บไซต์หรือโซเชียลมีเดียในช่องทางต่าง ๆ และมีตัวเลือกในการหางานที่หลากหลาย จึงได้เกิดไอเดียในการสร้างเว็บแอปพลิเคชันที่เป็นตัวกลางในการหางานให้กับผู้ที่ต้องการงานและผู้ว่าจ้าง


โดยมี features หลัก ๆ ดังนี้
* [**Feature: ผู้สมัครงานค้นหาและสมัครงาน**](#feature-ผู้สมัครงานค้นหาและสมัครงาน)
* [**Feature: ผู้สมัครงานดูประวัติการสมัครงาน**](#feature-ผู้สมัครงานดูประวัติการสมัครงาน)
* [**Feature: ผู้ว่าจ้างประกาศรับสมัครงาน**](#feature-ผู้ว่าจ้างประกาศรับสมัครงาน)
* [**Feature: ผู้ว่าจ้าง Hire หรือ Reject การสมัครงาน**](#feature-ผู้ว่าจ้าง-Hire-หรือ-Reject-การสมัครงาน)

# Feature ผู้สมัครงานค้นหาและสมัครงาน

### User Flow
<div align='center'><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task2/feat1_userflow.png' width='100%'></img></div>

### UI Flow
<div align='center'>
<table>
<tr>
<td><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task2/home_page.png' width='100%'></img>
</td>
<td><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task2/profile_page.png' width='100%'></img></td>
</tr>
<tr>
<th>Home Page</th>
<th>Profile Page</img></th>
</tr>
<tr>
<td><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task2/search_for_page.png' width='100%'></img>
</td>
<td><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task2/apply_page.png' width='100%'></img></td>
</tr>
<tr>
<th>Search Jobs Page</th>
<th>Apply Page</img></th>
</tr>
</table>
</div>


### Acceptance Test
> [**https://docs.google.com/spreadsheets/d/1DrzDDl_gk4Mh4RM-w8MI612OaUO3hKdxE0LmQdMj6oE/edit#gid=0**](https://docs.google.com/spreadsheets/d/1DrzDDl_gk4Mh4RM-w8MI612OaUO3hKdxE0LmQdMj6oE/edit#gid=0)

### Technical
<div align='center'><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main//wiki/task2/technical_flow.png' width='50%'></img></div>
<div align='center'><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main//wiki/task2/database_flow.png' width='50%'></img></div>

#### Frontend
* UI Design
* Coding - Nuxt.js
* Testing
* Deployment - AWS

#### Backend
* API Design
```
GET /profiles/:userId
POST /profiles/:userId
POST /search
POST /applications
```
* Develop
* Testing
* Deployment - AWS

#### Database
* MongoDB

***

# Feature ผู้สมัครงานดูประวัติการสมัครงาน

### User Flow
<div align='center'><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task2/feat2_userflow.png' width='60%'></img></div>

### UI Flow
<div align='center'>
<table>
<tr>
<td><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task2/home_page.png' width='100%'></img>
</td>
<td><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task2/applied_page.png' width='100%'></img></td>
</tr>
<tr>
<th>Home Page</th>
<th>Applied Page</img></th>
</tr>
</table>
</div>


### Acceptance Test
> [**https://docs.google.com/spreadsheets/d/1DrzDDl_gk4Mh4RM-w8MI612OaUO3hKdxE0LmQdMj6oE/edit#gid=482962811**](https://docs.google.com/spreadsheets/d/1DrzDDl_gk4Mh4RM-w8MI612OaUO3hKdxE0LmQdMj6oE/edit#gid=482962811)

### Technical

<div align='center'><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main//wiki/task2/technical_flow.png' width='50%'></img></div>
<div align='center'><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main//wiki/task2/database_flow.png' width='50%'></img></div>

#### Frontend
* UI Design
* Coding - Nuxt.js
* Testing
* Deployment - AWS

#### Backend
* API Design
```
GET /applications/:userId
```
* Develop
* Testing
* Deployment - AWS

#### Database
* MongoDB

***

# Feature: ผู้ว่าจ้างประกาศรับสมัครงาน

### User Flow
<div align='center'><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task2/feat3_userflow.png' width='100%'></img></div>

### UI Flow
<div align='center'>
<table>
<tr>
<td><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task2/home_page_company.png' width='100%'></img>
</td>
<td><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task2/profile_page_company.png' width='100%'></img></td>
</tr>
<tr>
<th>Home Page</th>
<th>Profile Page</img></th>
</tr>
<tr>
<th colspan="2"><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task2/create_hiring_page_company.png' width='50%'></img>
</th>
</tr>
<tr>
<th colspan="2">Create Hiring Page</th>
</tr>
</table>
</div>

### Acceptance Test
> [**https://docs.google.com/spreadsheets/d/1DrzDDl_gk4Mh4RM-w8MI612OaUO3hKdxE0LmQdMj6oE/edit#gid=101130074**](https://docs.google.com/spreadsheets/d/1DrzDDl_gk4Mh4RM-w8MI612OaUO3hKdxE0LmQdMj6oE/edit#gid=101130074)


### Technical
<div align='center'><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main//wiki/task2/technical_flow.png' width='50%'></img></div>
<div align='center'><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main//wiki/task2/database_flow.png' width='50%'></img></div>

#### Frontend
* UI Design
* Coding - Nuxt.js
* Testing
* Deployment - AWS

#### Backend
* API Design
```
GET /announcements/:companyId
GET /profiles/:companyId
POST /profiles/:companyId
POST /announcements
```
* Develop
* Testing
* Deployment - AWS

#### Database
* MongoDB

***

# Feature ผู้ว่าจ้าง Hire หรือ Reject การสมัครงาน

### User Flow
<div align='center'><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task2/feat4_userflow.png' width='60%'></img></div>


### UI Flow
<div align='center'>
<table>
<tr>
<td><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task2/home_page.png' width='100%'></img>
</td>
<td><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main/wiki/task2/application_page_company.png' width='100%'></img></td>
</tr>
<tr>
<th>Home Page</th>
<th>Application Page</img></th>
</tr>
</table>
</div>


### Acceptance Test
> [**https://docs.google.com/spreadsheets/d/1DrzDDl_gk4Mh4RM-w8MI612OaUO3hKdxE0LmQdMj6oE/edit#gid=1130105773**](https://docs.google.com/spreadsheets/d/1DrzDDl_gk4Mh4RM-w8MI612OaUO3hKdxE0LmQdMj6oE/edit#gid=1130105773)

### Technical
<div align='center'><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main//wiki/task2/technical_flow.png' width='50%'></img></div>
<div align='center'><img src='https://github.com/taritinth/sw-dev-tools-and-environments-project/blob/main//wiki/task2/database_flow.png' width='50%'></img></div>

#### Frontend
* UI Design
* Coding - Nuxt.js
* Testing
* Deployment - AWS

#### Backend
* API Design
```
PUT /applications/:id
```
* Develop
* Testing
* Deployment - AWS

#### Database
* MongoDB

***
[**Back to top**](#Flow-of-Jobjab)
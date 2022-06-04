You can run with _**docker-compose up**_

If you face any problem with docker-compose then please use this command and before that please create database in your local mysql named by **bp_accelerator**
** mvn spring-boot:run -Dspring-boot.run.profiles=local**


Curl to  add applicant with projects

`curl --location --request POST 'localhost:10222/applicant' \`
`--header 'Content-Type: application/json' \`
`--data-raw '{`
    `"name":"Sanjoy",`
    `"workEmailAddress":"sanjwoqqddye@gmail.com",`
    `"githubUser" : "sanjoy-sust",`
    `"projects":[{`
        `"name": "EMVs",`
        `"employmentMode": "EMPLOYED",`
        `"employmentCapacity": "PART_TIME",`
        `"durationInDays": 1223,`
        `"startYear": 2011,`
        `"role": "Jr. Engineer",`
        `"teamSize": 12,`
        `"repositoryLink": "github.com",`
        `"liveUrl": "sanjoy.com"`
    `}]`
`}'`

CURL to generate PDF

`curl --location --request GET 'localhost:10222/applicant/generate-pdf/sanjoyd.cse@gmail.com'`

Curl to get Overview all applicants

`curl --location --request GET 'localhost:10222/applicant' \`
`--data-raw ''`

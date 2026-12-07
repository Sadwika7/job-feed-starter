1. Fixed experience range checking so fresher jobs are identified correctly.
2. Updated city handling to recognize different capitalization and city aliases.
3. Fixed duplicate job detection when company, title, or city names have different capitalization or extra spaces.
4. Added job search by city and job title.
5. Added an option to show only fresher-friendly jobs.
6. Sorted job results by posting date, newest first.
7. Created a GET /jobs endpoint using Flask.
8. Added support for city and keyword filters through URL parameters.
9. Returned the filtered job listings in JSON format.
10. Kept the original tests and job data unchanged.
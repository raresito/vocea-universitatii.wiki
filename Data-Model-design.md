We used [dbdiagrams ](https://dbdiagram.io/d/vocea-universitatii-653d411cffbf5169f0a4e7c4) to model the data.

`Also used the following ChatGPT prompt to validate assist in modeling the data:  `

`Could you design me a database diagram that respects the following statements?`
`* Each academic_years has multiple study_programs`
`* Each study program has instances in multiple academic_years`
`* Each study_program has multiple disciplines.`
`* Each discipline can be associated with multiple study_programs`
`* Each discipline has multiple activities`
`* Each study program has multiple student_cohorts`
`* Each discipline can have multiple student_cohorts`
`* Each student_cohort can be composed of multiple sub_student_cohorts. `
`* Each sub_student_cohort can be associated to an activity`
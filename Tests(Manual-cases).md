| Test Case ID | Description | Input | Expected Output |
|--------------|-------------|-------|-----------------|
| TC01 | Add a new client record with all fields filled | Client details: Phone number, Name, Surname, Car details, Services, Discount, Photos, Status | Success: Client record added, SMS sent to client |
| TC02 | Attempt to add a client record with missing required fields | Incomplete client details | Failure: Prompt to fill in missing fields |
| TC03 | Edit an existing client record | Client details: New phone number, Car details, Services | Success: Client record updated |
| TC04 | Delete an existing client record | Client ID | Success: Client record deleted |
| TC05 | Add a new service | Service details: Name, Price, Percentage | Success: Service added |
| TC06 | Edit an existing service | Service details: New price | Success: Service updated |
| TC07 | Delete an existing service | Service ID | Success: Service deleted |
| TC08 | Add a new employer | Employer details: Name, Surname, Phone number | Success: Employer added |
| TC09 | Edit an existing employer | Employer details: New phone number | Success: Employer updated |
| TC10 | Delete an existing employer | Employer ID | Success: Employer deleted |
| TC11 | Add a new cost | Cost details: Name, Description, Value | Success: Cost added |
| TC12 | Edit an existing cost | Cost details: New description | Success: Cost updated |
| TC13 | Delete an existing cost | Cost ID | Success: Cost deleted |
| TC14 | Calculate salary for an employer | Employer ID, Month | Salary calculated |
| TC15 | Calculate all costs (including salary) for a month | Month | Total costs calculated |
| TC16 | Calculate service profit for a month | Month | Service profit calculated |
| TC17 | Add a new record with all fields filled | Record details: Client, Car details, Services, Discount, Photos, Status | Success: Record added, SMS sent to client |
| TC18 | Attempt to add a record with missing required fields | Incomplete record details | Failure: Prompt to fill in missing fields |
| TC19 | Edit an existing record | Record details: New client, New services | Success: Record updated |
| TC20 | Delete an existing record | Record ID | Success: Record deleted |
| TC21 | Change status of a record to 'In Work' | Record ID | Success: Status changed, SMS sent to client |
| TC22 | Change status of a record to 'Wait' | Record ID | Success: Status changed, SMS sent to client |
| TC23 | Change status of a record to 'Ended' | Record ID | Success: Status changed, SMS sent to client |
| TC24 | Change status of a record to 'Refusal' | Record ID | Success: Status changed, SMS sent to client |
| TC25 | Attempt to change status of a non-existent record | Invalid Record ID | Failure: Record not found |
| TC26 | Add a new photo to a record | Record ID, Photo | Success: Photo added |
| TC27 | View list of photos for a record | Record ID | Photos displayed |
| TC28 | Attempt to view photos for a non-existent record | Invalid Record ID | Failure: Record not found |
| TC29 | Calculate total revenue for a month | Month | Total revenue calculated |
| TC30 | Generate report for a month | Month | Report generated and displayed |
| TC31 | Add a new client with unique phone number | Client details: Unique Phone number, Name, Surname, Car details, Services, Discount, Photos, Status | Success: Client record added, SMS sent to client |
| TC32 | Attempt to add a client with existing phone number | Existing Phone number, Name, Surname, Car details, Services, Discount, Photos, Status | Failure: Prompt to use a unique phone number |
| TC33 | Edit an existing client record with new car details | Client details: Phone number, New Car details | Success: Client record updated |
| TC34 | Delete an existing service with multiple dependencies | Service ID, Associated records | Success: Service deleted, Associated records updated |
| TC35 | Add a new employer with unique phone number | Employer details: Name, Surname, Unique Phone number | Success: Employer added |
| TC36 | Attempt to add an employer with existing phone number | Existing Name, Surname, Phone number | Failure: Prompt to use a unique phone number |
| TC37 | Edit an existing employer record with new surname | Employer details: Name, New Surname | Success: Employer record updated |
| TC38 | Delete an existing employer with associated records | Employer ID, Associated records | Success: Employer deleted, Associated records updated |
| TC39 | Add a new cost with unique name | Cost details: Unique Name, Description, Value | Success: Cost added |
| TC40 | Attempt to add a cost with existing name | Existing Name, Description, Value | Failure: Prompt to use a unique name |
| TC41 | Edit an existing cost record with new description | Cost details: Name, New Description | Success: Cost record updated |
| TC42 | Delete an existing cost with multiple dependencies | Cost ID, Associated records | Success: Cost deleted, Associated records updated |
| TC43 | Calculate salary for an employer with no recorded hours | Employer ID | Salary: 0 |
| TC44 | Calculate total costs for a month with no recorded costs | Month | Total costs: 0 |
| TC45 | Calculate service profit for a month with no recorded revenue | Month | Service profit: 0 |
| TC46 | Add a new record with minimal details | Client details: Phone number, Status | Success: Record added, SMS sent to client |
| TC47 | Attempt to add a record with invalid client phone number | Invalid Phone number, Status | Failure: Prompt to enter a valid phone number |
| TC48 | Edit an existing record with invalid client details | Record ID, Invalid Client details | Failure: Prompt to enter valid client details |
| TC49 | Delete an existing record with invalid ID | Invalid Record ID | Failure: Record not found |
| TC50 | Change status of a record to 'Invalid Status' | Record ID, Invalid Status | Failure: Prompt to select a valid status |
| TC51 | Attempt to change status of a record with no associated client | Record ID | Failure: Record has no associated client |
| TC52 | Add a new photo to a non-existent record | Non-existent Record ID, Photo | Failure: Record not found |
| TC53 | View list of photos for a record with no photos | Record ID | No photos found |
| TC54 | Calculate total revenue for a month with no recorded revenue | Month | Total revenue: 0 |
| TC55 | Generate report for a month with no records | Month | Empty report displayed |
| TC56 | Attempt to edit a non-existent record | Non-existent Record ID, New client details | Failure: Record not found |
| TC57 | Attempt to edit a record with invalid services | Record ID, Invalid service details | Failure: Prompt to enter valid service details |
| TC58 | Attempt to delete a non-existent service | Non-existent Service ID | Failure: Service not found |
| TC59 | Attempt to delete a service with associated records | Service ID, Associated records | Failure: Prompt to remove associated records first |
| TC60 | Attempt to edit a non-existent service | Non-existent Service ID, New service details | Failure: Service not found |
| TC61 | Attempt to edit a service with invalid price | Service ID, Invalid price | Failure: Prompt to enter valid price |
| TC62 | Attempt to delete a non-existent employer | Non-existent Employer ID | Failure: Employer not found |
| TC63 | Attempt to delete an employer with associated records | Employer ID, Associated records | Failure: Prompt to remove associated records first |
| TC64 | Attempt to edit a non-existent employer | Non-existent Employer ID, New employer details | Failure: Employer not found |
| TC65 | Attempt to edit an employer with invalid phone number | Employer ID, Invalid phone number | Failure: Prompt to enter valid phone number |
| TC66 | Attempt to delete a non-existent cost | Non-existent Cost ID | Failure: Cost not found |
| TC67 | Attempt to edit a non-existent cost | Non-existent Cost ID, New cost details | Failure: Cost not found |
| TC68 | Attempt to edit a cost with invalid value | Cost ID, Invalid value | Failure: Prompt to enter valid value |
| TC69 | Attempt to delete a cost with associated records | Cost ID, Associated records | Failure: Prompt to remove associated records first |
| TC70 | Attempt to change status of a record with invalid status | Record ID, Invalid status | Failure: Prompt to select a valid status |
| TC71 | Attempt to change status of a record without notifying client | Record ID, New status | Failure: Client not notified |
| TC72 | Add a new photo to a record with invalid format | Record ID, Invalid photo format | Failure: Prompt to upload valid photo format |
| TC73 | Attempt to view photos for a record with no photos available | Record ID | No photos found |
| TC74 | Attempt to calculate total revenue for an invalid month | Invalid Month | Failure: Prompt to select a valid month |
| TC75 | Attempt to generate a report for an invalid month | Invalid Month | Failure: Prompt to select a valid month |
| TC76 | Attempt to add a new client with invalid phone number format | Invalid Phone number format, Name, Surname | Failure: Prompt to enter valid phone number format |
| TC77 | Attempt to add a new service with invalid name format | Invalid Service name format, Price, Percentage | Failure: Prompt to enter valid service name format |
| TC78 | Attempt to add a new employer with invalid phone number format | Name, Surname, Invalid Phone number format | Failure: Prompt to enter valid phone number format |
| TC79 | Attempt to add a new cost with invalid name format | Invalid Cost name format, Description, Value | Failure: Prompt to enter valid cost name format |
| TC80 | Attempt to add a new record with invalid phone number format | Invalid Phone number format, Car details, Services | Failure: Prompt to enter valid phone number format |
| TC81 | Attempt to edit an existing client record with invalid phone number format | Record ID, Invalid Phone number format | Failure: Prompt to enter valid phone number format |
| TC82 | Attempt to edit an existing service with invalid price format | Record ID, Invalid Price format | Failure: Prompt to enter valid price format |
| TC83 | Attempt to edit an existing employer record with invalid phone number format | Record ID, Invalid Phone number format | Failure: Prompt to enter valid phone number format |
| TC84 | Attempt to edit an existing cost record with invalid value format | Record ID, Invalid Value format | Failure: Prompt to enter valid value format |
| TC85 | Attempt to edit an existing record with invalid status | Record ID, Invalid status | Failure: Prompt to enter valid status |
| TC86 | Attempt to add a new photo to a record with invalid file size | Record ID, Invalid photo file size | Failure: Prompt to upload photo within size limit |
| TC87 | Attempt to add a new client with excessively long name | Long Name, Surname, Phone number | Failure: Prompt to enter shorter name |
| TC88 | Attempt to add a new service with excessively long name | Long Service name, Price, Percentage | Failure: Prompt to enter shorter service name |
| TC89 | Attempt to add a new employer with excessively long name | Long Name, Surname, Phone number | Failure: Prompt to enter shorter name |
| TC90 | Attempt to add a new cost with excessively long name | Long Cost name, Description, Value | Failure: Prompt to enter shorter cost name |
| TC91 | Attempt to add a new record with excessively long car brand | Phone number, Long car brand, Car model, Services | Failure: Prompt to enter shorter car brand |
| TC92 | Attempt to edit an existing client record with excessively long surname | Record ID, Long Surname | Failure: Prompt to enter shorter surname |
| TC93 | Attempt to edit an existing service with excessively long description | Record ID, Long Description | Failure: Prompt to enter shorter description |
| TC94 | Attempt to edit an existing employer record with excessively long surname | Record ID, Long Surname | Failure: Prompt to enter shorter surname |
| TC95 | Attempt to edit an existing cost record with excessively long description | Record ID, Long Description | Failure: Prompt to enter shorter description |
| TC96 | Attempt to change status of a record with excessively long status | Record ID, Long Status | Failure: Prompt to enter shorter status |
| TC97 | Attempt to add a new photo to a record with excessively large file size | Record ID, Large photo file | Failure: Prompt to upload smaller photo file |
| TC98 | Attempt to add a new client with empty name | Empty Name, Surname, Phone number | Failure: Prompt to enter name |
| TC99 | Attempt to add a new service with zero price | Name, 0 Price, Percentage | Failure: Prompt to enter valid price |
| TC100 | Attempt to add a new employer with empty phone number | Name, Surname, Empty Phone number | Failure: Prompt to enter phone number |

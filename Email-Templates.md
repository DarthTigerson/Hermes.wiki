# Email Template
`A user must be part of a role that has Admin access enabled to use the following features.`

## How to enable E-mail Triggers
- Click the drop down menu on the top right corner of the screen and select 'Settings'.
- In the triggers panel select the changes you would like to make.
- Click 'Update Settings' when done.

## Variable list
`{full_name}`
`{start_date}`
`{end_date}`
`{company_email}`
`{job_title}`
`{current_employer}`
`{direct_manager}`
`{employment_contract}`
`{employment_type}`
`{site}`
`{hr_department}`
`{business_unit}`
`{business_verticle}`
`{brand_code}`
`{product_code}`
`{department}`

## Samples
### Onboarding
Subject: `New Onboarding Notification: {full_name}`
Body:
```
<!DOCTYPE html>
<html>
<head>
    <title>New Onboarding Notification: {full_name}</title>
</head>
<body>
    <h1><img src="https://cdn-icons-png.flaticon.com/64/4793/4793084.png" alt="Hermes logo" height="40px" style="padding-right: 10px;">Hermes</h1>
    <h2>New Onboarding: {full_name}</h2>
    <p>This email is to notify you of the following new employee:</p>
    <br>
    <p>Full name: {full_name}</p>
    <p>Start date: {start_date}</p>
    <p>End date: {end_date}</p>
    <p>Email: {company_email}</p>
    <p>Job title: {job_title}</p>
    <p>Current Employer: {current_employer}</p>
    <p>Reports to: {direct_manager}</p>
    <p>Employment contract: {employment_contract}</p>
    <p>Employment type: {employment_type}</p>
    <p>Site: {site}</p>
    <p>HR Department: {hr_department}</p>
    <p>Business Unit: {business_unit}</p>
    <p>Business Vertical: {business_verticle}</p>
    <p>Brand Code: {brand_code}</p>
    <p>Product Code: {product_code}</p>
    <p>Department: {department}</p>
</body>
</html>

<style>
    body {
        font-family: Arial, sans-serif;
    }
    h1, h2 {
        color: #333;
    }
    p {
        color: #666;
        margin: 0;
    }
</style>
```

### Employee Update
Subject: `Employee Update Notification: {full_name}`
Body:
```
<!DOCTYPE html>
<html>
<head>
    <title>Employee Update Notification: {full_name}</title>
</head>
<body>
    <h1><img src="https://cdn-icons-png.flaticon.com/64/4793/4793084.png" alt="Hermes logo" height="40px" style="padding-right: 10px;">Hermes</h1>
    <h2>Employee Update: {full_name}</h2>
    <p>This email is to notify you of an update for the following employee:</p>
    <br>
    <p>Full name: {full_name}</p>
    <p>Start date: {start_date}</p>
    <p>End date: {end_date}</p>
    <p>Email: {company_email}</p>
    <p>Job title: {job_title}</p>
    <p>Current Employer: {current_employer}</p>
    <p>Reports to: {direct_manager}</p>
    <p>Employment contract: {employment_contract}</p>
    <p>Employment type: {employment_type}</p>
    <p>Site: {site}</p>
    <p>HR Department: {hr_department}</p>
    <p>Business Unit: {business_unit}</p>
    <p>Business Vertical: {business_verticle}</p>
    <p>Brand Code: {brand_code}</p>
    <p>Product Code: {product_code}</p>
    <p>Department: {department}</p>
</body>
</html>

<style>
    body {
        font-family: Arial, sans-serif;
    }
    h1, h2 {
        color: #333;
    }
    p {
        color: #666;
        margin: 0;
    }
</style>
```

### Offboarding 
Subject: `Employee Offboarding Notification: {full_name}`
Body:
```
<!DOCTYPE html>
<html>
<head>
    <title>Offboarding Notification: {full_name}</title>
</head>
<body>
    <h1><img src="https://cdn-icons-png.flaticon.com/64/4793/4793084.png" alt="Hermes logo" height="40px" style="padding-right: 10px;">Hermes</h1>
    <h2>Offboarding Notification: {full_name}</h2>
    <p>This email is to notify you of an update for the following employee:</p>
    <br>
    <p>Full name: {full_name}</p>
    <p>Start date: {start_date}</p>
    <p>End date: {end_date}</p>
    <p>Email: {company_email}</p>
    <p>Job title: {job_title}</p>
    <p>Current Employer: {current_employer}</p>
    <p>Reports to: {direct_manager}</p>
    <p>Employment contract: {employment_contract}</p>
    <p>Employment type: {employment_type}</p>
    <p>Site: {site}</p>
    <p>HR Department: {hr_department}</p>
    <p>Business Unit: {business_unit}</p>
    <p>Business Vertical: {business_verticle}</p>
    <p>Brand Code: {brand_code}</p>
    <p>Product Code: {product_code}</p>
    <p>Department: {department}</p>
</body>
</html>

<style>
    body {
        font-family: Arial, sans-serif;
    }
    h1, h2 {
        color: #333;
    }
    p {
        color: #666;
        margin: 0;
    }
</style>
```

### Welcome Mail 
Subject: `Welcome: {full_name}`
Body:
```
<!DOCTYPE html>
<html>
<head>
    <title>Welcome: {full_name}</title>
</head>
<body>
    <h1><img src="https://cdn-icons-png.flaticon.com/64/4793/4793084.png" alt="Hermes logo" height="40px" style="padding-right: 10px;">Hermes</h1>
    <h2>Welcome: {full_name}</h2>
    <p>We're excited to have you on board. Here are some details about your new role:</p>
    <br>
    <p>Full name: {full_name}</p>
    <p>Start date: {start_date}</p>
    <p>End date: {end_date}</p>
    <p>Email: {company_email}</p>
    <p>Job title: {job_title}</p>
    <p>Current Employer: {current_employer}</p>
    <p>Reports to: {direct_manager}</p>
    <p>Employment contract: {employment_contract}</p>
    <p>Employment type: {employment_type}</p>
    <p>Site: {site}</p>
    <p>HR Department: {hr_department}</p>
    <p>Business Unit: {business_unit}</p>
    <p>Business Vertical: {business_verticle}</p>
    <p>Brand Code: {brand_code}</p>
    <p>Product Code: {product_code}</p>
    <p>Department: {department}</p>
</body>
</html>

<style>
    body {
        font-family: Arial, sans-serif;
    }
    h1, h2 {
        color: #333;
    }
    p {
        color: #666;
        margin: 0;
    }
</style>
```
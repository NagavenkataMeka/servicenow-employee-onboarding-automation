# ServiceNow Employee Onboarding Automation

## Overview

This project demonstrates a fully automated employee onboarding solution built on the ServiceNow platform. It streamlines the onboarding lifecycle by orchestrating tasks across IT, HR, and Facilities teams using Service Catalog, Flow Designer, and integrations.

The solution eliminates manual delays, improves user experience, and ensures consistent provisioning for new hires in enterprise environments.

---

## Key Features

* Service Catalog request for new hire onboarding
* End-to-end workflow automation across HR, IT, and Facilities
* Multi-level approval process
* Automated task creation and assignment
* User provisioning (LDAP / Active Directory simulation)
* Notification and status tracking
* SLA tracking for onboarding tasks

---

## Architecture Overview

Core ServiceNow components used:

* Service Catalog – request entry interface
* Flow Designer – workflow orchestration
* User Table (sys_user) – employee record creation
* LDAP / Active Directory (simulated) – user provisioning
* CMDB – asset and configuration mapping
* Notifications – communication updates
* SLA Engine – performance tracking

---

## Repository Structure

servicenow-employee-onboarding-automation/
│── README.md
│── scripts/
│   ├── business_rules/
│   ├── script_includes/
│   ├── catalog_client_scripts/
│── flows/
│── documentation/
│── architecture/

---

## Use Case: Employee Onboarding

### Business Requirement

Automate onboarding for new employees including:

* Account creation
* Laptop provisioning
* Email setup
* Access assignment

---

## Workflow Process

1. Request submitted via Service Catalog
2. Manager approval triggered
3. HR team notified
4. IT tasks created:

   * Create user account
   * Assign laptop
   * Provide system access
5. Facilities task created for workspace allocation
6. Notifications sent at each stage
7. SLA tracking ensures timely completion

---

## Catalog Client Script Example

```javascript
function onChange(control, oldValue, newValue, isLoading) {
    if (newValue == 'Contractor') {
        g_form.setMandatory('end_date', true);
    } else {
        g_form.setMandatory('end_date', false);
    }
}
```

---

## Business Rule Example

```javascript
(function executeRule(current, previous) {

    var user = new GlideRecord('sys_user');
    user.initialize();
    user.first_name = current.first_name;
    user.last_name = current.last_name;
    user.email = current.email;
    user.insert();

})(current, previous);
```

---

## Script Include Example

```javascript
var OnboardingUtils = Class.create();
OnboardingUtils.prototype = {

    createUser: function(firstName, lastName, email) {
        var user = new GlideRecord('sys_user');
        user.initialize();
        user.first_name = firstName;
        user.last_name = lastName;
        user.email = email;
        return user.insert();
    }

};
```

---

## Integration Example (LDAP Simulation)

```javascript
var ldap = new GlideRecord('ldap_server_config');
ldap.query();
while (ldap.next()) {
    gs.info('Connecting to LDAP Server: ' + ldap.name);
}
```

---

## Business Impact

* Reduced onboarding delays through automation
* Improved process efficiency and consistency
* Decreased manual workload for service desk teams
* Enhanced cross-team coordination

---

## Future Enhancements

* AI-based onboarding recommendations
* Cloud account provisioning (AWS/Azure)
* Real-time onboarding dashboard
* Role-based access automation

---

## Author

Naga Venkat Meka
ServiceNow Developer

Email: [nagavenkatmeka9@gmail.com](mailto:nagavenkatmeka9@gmail.com)
LinkedIn: (add your profile link)

---

## Support

If you find this project useful, consider starring the repository.
a

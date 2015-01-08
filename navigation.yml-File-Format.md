Here is the navigation.yml file format.

    pages:    
        Portal.Pages.Name:
            description: "Home Page"
            display_name: "Home"
            portal: Core, SIS, Teacher, Student
            sort: 1
    form_groups:
        Portal.FormGroups.Name:
            description: "Group Description"
            display_name: Display Name
            portal: Core, SIS, Teacher, Student
            sort: 1
    forms:
        Portal.Forms.Name:
            description: "Form Description"
            display_name: Form Display Name
            parent: Portal.FormGroups.Name
            route: route
            sort: 1
            tabs:
                Portal.Forms.FormName.Tabs.Name:
                    description: "Tab Description"
                    display_name: Tab Display Name
                    route: route
                    sort: 1
            actions_menu:
                Portal.Forms.FormName.Actions.Name:
                    description: "Action Description"
                    display_name: Action Display Name
                    delete_confirmation: "Confirmation Message"
                    divider_before: true
                    record_loaded: true
                    route: route
                    sort: 1
            reports_menu:
                Portal.Forms.FormName.Reports.Name:
                    description: "Report Description"
                    display_name: Report Display Name
                    route: route
                    sort: 1
    report_groups:
        Namespace.ReportGroups.Name:
            description: "Group Description"
            display_name: Display Name
            portal: Core, SIS, Teacher, Student
            sort: 1
    reports:
        Namespace.Reports.Name:
            description: "Report Description"
            display_name: Display Name
            parent: Namespace.Parent
            route: route
            sort: 1
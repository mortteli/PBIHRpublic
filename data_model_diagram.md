# Power BI HR Data Model Diagram

```mermaid
erDiagram
    %% Dimension Tables
    d_date {
        int64 date_key PK
        datetime full_date
        int64 year
        int64 quarter
        int64 month
        string month_name
        string year_month
        int64 week_number
        int64 day_of_month
        int64 day_of_week
        string day_name
        boolean is_weekend
        boolean is_finnish_holiday
        string holiday_name
        boolean is_working_day
        boolean is_month_end
    }
    
    d_employee {
        int64 employee_key PK
        string employee_id
        string first_name
        string last_name
        string full_name
        string email
        string gender
        string age_band
        string nationality
        string employee_type
        boolean union_member
        string collective_agreement
        datetime hire_date
        int64 original_hire_date_key FK
        boolean requires_health_monitoring
        datetime last_occupational_health_check
    }
    
    d_department {
        int64 department_key PK
        string department_id
        string department_name
        string department_name_finnish
        string parent_department
        string division
        string cost_center
        boolean is_production
        boolean is_knowledge_work
        boolean shift_work_required
        string safety_risk_level
        boolean is_unionized
        string union_name
    }
    
    d_jobrole {
        int64 job_role_key PK
        string job_role_id
        string job_title
        string job_title_finnish
        string job_family
        string job_level
        boolean is_management
        string work_type
        string physical_demands
        boolean requires_certification
        boolean requires_safety_training
        string salary_grade
        string typical_shift_pattern
    }
    
    d_location {
        int64 location_key PK
        string location_id
        string location_name
        string office_name
        string city
        string municipality
        string region
        string country
        string country_code
        string location_type
        boolean is_manufacturing_site
        boolean has_production_line
        int64 facility_size_sqm
        int64 max_occupancy
        boolean has_occupational_health_service
        string timezone
    }
    
    d_shiftpattern {
        int64 shift_pattern_key PK
        string shift_pattern_id
        string shift_name
        string shift_type
        string shift_start_time
        string shift_end_time
        double shift_duration_hours
        boolean includes_nights
        boolean includes_weekends
        int64 rotation_cycle_days
        double night_premium_pct
        double weekend_premium_pct
        double evening_premium_pct
    }
    
    d_trainingcourse {
        int64 training_course_key PK
        string course_id
        string course_name
        string course_name_finnish
        string course_category
        string course_type
        string course_provider
        double duration_hours
        int64 max_participants
        string language
        boolean is_mandatory
        boolean is_certification
        int64 certification_valid_months
        string prerequisite_course_id
        double cost_per_participant
        boolean requires_travel
        boolean can_be_remote
        string skill_tags
        string job_family_relevance
        boolean is_active
        datetime created_date
        datetime last_updated_date
    }
    
    d_traininginstructor {
        int64 instructor_key PK
        string instructor_id
        string instructor_name
        string instructor_type
        int64 employee_key FK
        string company_name
        string email
        string phone
        string certifications
        string specialization_areas
        int64 years_experience
        double avg_rating
        int64 total_sessions_delivered
        boolean is_active
    }
    
    %% Fact Tables
    f_absences {
        int64 absence_key PK
        int64 employee_key FK
        int64 start_date_key FK
        int64 end_date_key FK
        int64 location_key FK
        int64 department_key FK
        string absence_type
        string absence_reason
        boolean is_work_related
        boolean is_long_term
        int64 total_days
        double total_hours
        boolean is_paid
        boolean affects_fte
        boolean has_doctors_certificate
        int64 waiting_period_days
        int64 employer_paid_days
        int64 kela_paid_days
        int64 actual_return_date_key FK
        boolean is_early_return
        boolean is_delayed_return
    }
    
    f_employment {
        int64 employment_key PK
        int64 employee_key FK
        int64 start_date_key FK
        int64 end_date_key FK
        int64 department_key FK
        int64 location_key FK
        int64 job_role_key FK
        int64 shift_pattern_key FK
        double fte_amount
        boolean is_termination
        string termination_type
        int64 tenure_days
        boolean is_active
        boolean is_voluntary_exit
        boolean is_regrettable_exit
    }
    
    f_workhours {
        int64 work_hours_key PK
        int64 employee_key FK
        int64 date_key FK
        int64 location_key FK
        int64 department_key FK
        int64 shift_pattern_key FK
        double scheduled_hours
        double actual_hours
        double regular_hours
        double overtime_hours
        double night_shift_hours
        double weekend_hours
        double flex_hours_balance
        double vacation_hours_accrued
        double vacation_hours_used
        boolean is_remote
        boolean is_onsite
        boolean is_travel_day
        string production_line_id
        double machine_downtime_hours
    }
    
    f_training {
        int64 training_key PK
        int64 employee_key FK
        int64 training_course_key FK
        int64 training_date_key FK
        int64 completion_date_key FK
        int64 location_key FK
        int64 department_key FK
        int64 job_role_key FK
        int64 instructor_key FK
        string training_format
        string session_id
        string completion_status
        double attendance_pct
        double score_percentage
        boolean passed
        double scheduled_hours
        double actual_hours_attended
        double study_hours
        double training_cost
        double travel_cost
        double accommodation_cost
        boolean certification_issued
        string certification_number
        int64 certification_expiry_date_key FK
        boolean is_mandatory_training
        boolean was_required_by_job
        boolean is_compliance_training
        boolean is_recertification
        double participant_rating
        string participant_feedback
        boolean manager_approved
        int64 pre_training_skill_level
        int64 post_training_skill_level
        boolean skills_applied_on_job
    }
    
    f_monthlysummary {
        int64 summary_key PK
        int64 month_date_key FK
        int64 location_key FK
        int64 department_key FK
        int64 avg_headcount
        double avg_fte
        int64 beginning_headcount
        int64 ending_headcount
        int64 new_hires
        int64 terminations
        int64 voluntary_exits
        double attrition_rate_pct
        double voluntary_attrition_rate_pct
        double total_scheduled_hours
        double total_actual_hours
        double total_overtime_hours
        double avg_overtime_per_employee
        int64 total_sick_leave_days
        double total_sick_leave_hours
        double avg_sick_days_per_employee
        double sick_leave_rate_pct
        int64 long_term_sick_leaves
        int64 work_related_absences
        int64 total_vacation_days
        int64 total_parental_leave_days
        int64 employees_with_high_overtime
        int64 employees_with_negative_flex
        double avg_flex_balance_hours
        double total_training_hours
        double total_training_cost
        int64 employees_trained
        double avg_training_hours_per_employee
        double mandatory_training_completion_pct
        int64 certifications_issued
        int64 certifications_expired
    }
    
    %% Bridge/Junction Tables
    b_jobroletrainingreq {
        int64 job_role_key FK
        int64 training_course_key FK
        boolean is_mandatory
        int64 required_within_days
        int64 recertification_frequency_months
        string priority_level
        datetime effective_date
        datetime expiry_date
    }
    
    %% Raw Data Tables
    rawsurveycsv {
        string survey_id
        string survey_type
        int64 employee_key FK
        string employee_id
        string survey_date
        int64 survey_date_key FK
        string termination_date
        int64 termination_date_key FK
        int64 location_key FK
        int64 department_key FK
        int64 job_role_key FK
        int64 manager_key FK
        boolean has_horrible_manager
        boolean is_voluntary_exit
        boolean is_regrettable_exit
        int64 tenure_days
        string primary_reason
        string consideration_period
        int64 role_satisfaction
        int64 compensation_satisfaction
        int64 work_life_balance
        int64 manager_satisfaction
        string would_recommend
        string retention_factors
        string additional_comments
        double overall_satisfaction
        int64 nps
        string primary_concern
        string comments
        int64 compensation
        int64 management
        int64 career_growth
        int64 team
    }
    
    rawsurveyjson {
        string survey_id
        string survey_type
        string respondent_id
        string employee_id
        int64 employee_key FK
        string respondent_name
        string respondent_email
        string submitted_date
        int64 submitted_date_key FK
        string submitted_timestamp
        int64 location_key FK
        int64 department_key FK
        int64 job_role_key FK
        int64 manager_key FK
        boolean has_horrible_manager
        double overall_satisfaction_score
        int64 nps_score
        boolean is_at_risk
        boolean would_recommend
        boolean is_voluntary_exit
        boolean is_regrettable_exit
        int64 tenure_days
        string termination_date
        int64 termination_date_key FK
        int64 year
        string answers_json
        string questions_json
        string survey_json
    }
    
    %% Relationships
    d_date ||--o{ f_absences : "start_date_key"
    d_date ||--o{ f_absences : "end_date_key"
    d_date ||--o{ f_absences : "actual_return_date_key"
    d_date ||--o{ f_employment : "start_date_key"
    d_date ||--o{ f_employment : "end_date_key"
    d_date ||--o{ f_workhours : "date_key"
    d_date ||--o{ f_training : "training_date_key"
    d_date ||--o{ f_training : "completion_date_key"
    d_date ||--o{ f_training : "certification_expiry_date_key"
    d_date ||--o{ f_monthlysummary : "month_date_key"
    d_date ||--o{ rawsurveycsv : "survey_date_key"
    d_date ||--o{ rawsurveycsv : "termination_date_key"
    d_date ||--o{ rawsurveyjson : "submitted_date_key"
    d_date ||--o{ rawsurveyjson : "termination_date_key"
    d_date ||--o{ d_employee : "original_hire_date_key"
    
    d_employee ||--o{ f_absences : "employee_key"
    d_employee ||--o{ f_employment : "employee_key"
    d_employee ||--o{ f_workhours : "employee_key"
    d_employee ||--o{ f_training : "employee_key"
    d_employee ||--o{ rawsurveycsv : "employee_key"
    d_employee ||--o{ rawsurveyjson : "employee_key"
    d_employee ||--o{ d_traininginstructor : "employee_key"
    
    d_department ||--o{ f_absences : "department_key"
    d_department ||--o{ f_employment : "department_key"
    d_department ||--o{ f_workhours : "department_key"
    d_department ||--o{ f_training : "department_key"
    d_department ||--o{ f_monthlysummary : "department_key"
    d_department ||--o{ rawsurveycsv : "department_key"
    d_department ||--o{ rawsurveyjson : "department_key"
    
    d_location ||--o{ f_absences : "location_key"
    d_location ||--o{ f_employment : "location_key"
    d_location ||--o{ f_workhours : "location_key"
    d_location ||--o{ f_training : "location_key"
    d_location ||--o{ f_monthlysummary : "location_key"
    d_location ||--o{ rawsurveycsv : "location_key"
    d_location ||--o{ rawsurveyjson : "location_key"
    
    d_jobrole ||--o{ f_employment : "job_role_key"
    d_jobrole ||--o{ f_training : "job_role_key"
    d_jobrole ||--o{ b_jobroletrainingreq : "job_role_key"
    d_jobrole ||--o{ rawsurveycsv : "job_role_key"
    d_jobrole ||--o{ rawsurveyjson : "job_role_key"
    
    d_shiftpattern ||--o{ f_employment : "shift_pattern_key"
    d_shiftpattern ||--o{ f_workhours : "shift_pattern_key"
    
    d_trainingcourse ||--o{ f_training : "training_course_key"
    d_trainingcourse ||--o{ b_jobroletrainingreq : "training_course_key"
    
    d_traininginstructor ||--o{ f_training : "instructor_key"
```

## Data Model Overview

This Power BI semantic model represents an HR analytics data warehouse with the following structure:

### Dimension Tables (d_*)
- **d_date**: Date dimension with Finnish holiday information
- **d_employee**: Employee master data
- **d_department**: Department information (includes Finnish names)
- **d_jobrole**: Job role definitions
- **d_location**: Location/office information
- **d_shiftpattern**: Shift pattern definitions
- **d_trainingcourse**: Training course catalog
- **d_traininginstructor**: Instructor information

### Fact Tables (f_*)
- **f_absences**: Absence records with hours and details
- **f_employment**: Employment history and assignments
- **f_workhours**: Daily work hours tracking
- **f_training**: Training completion records
- **f_monthlysummary**: Pre-aggregated monthly metrics

### Bridge Tables (b_*)
- **b_jobroletrainingreq**: Many-to-many relationship between job roles and required training

### Raw Data Tables
- **rawsurveycsv**: Employee survey data (CSV format)
- **rawsurveyjson**: Employee survey data (JSON format)


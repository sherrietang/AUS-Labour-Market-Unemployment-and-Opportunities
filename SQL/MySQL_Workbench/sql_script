
CREATE TABLE labour_market.jsa_internet_vacancies_state_quarterly AS
SELECT
    Skill_Level,
    ANZSCO_CODE,
    Occupation,
    State,
    DATE_ADD(
        MAKEDATE(YEAR(STR_TO_DATE(Period, '%d/%m/%Y')), 1),
        INTERVAL (QUARTER(STR_TO_DATE(Period, '%d/%m/%Y')) - 1) * 3 MONTH
    ) AS Period,
    SUM(CAST(Job_Vacancies AS DECIMAL(15,3))) AS Job_Vacancies
FROM labour_market.jsa_internet_vacancies_state_monthly
GROUP BY
    Skill_Level,
    ANZSCO_CODE,
    Occupation,
    State,
    DATE_ADD(
        MAKEDATE(YEAR(STR_TO_DATE(Period, '%d/%m/%Y')), 1),
        INTERVAL (QUARTER(STR_TO_DATE(Period, '%d/%m/%Y')) - 1) * 3 MONTH
    )CREATE TABLE labour_market.jsa_internet_vacancies_state_quarterly AS
SELECT
    Skill_Level,
    ANZSCO_CODE,
    Occupation,
    State,
    DATE_ADD(
        MAKEDATE(YEAR(STR_TO_DATE(Period, '%d/%m/%Y')), 1),
        INTERVAL (QUARTER(STR_TO_DATE(Period, '%d/%m/%Y')) - 1) * 3 MONTH
    ) AS Period,
    SUM(CAST(Job_Vacancies AS DECIMAL(15,3))) AS Job_Vacancies
FROM labour_market.jsa_internet_vacancies_state_monthly
GROUP BY
    Skill_Level,
    ANZSCO_CODE,
    Occupation,
    State,
    DATE_ADD(
        MAKEDATE(YEAR(STR_TO_DATE(Period, '%d/%m/%Y')), 1),
        INTERVAL (QUARTER(STR_TO_DATE(Period, '%d/%m/%Y')) - 1) * 3 MONTH
    );
SELECT
    Skill_Level,
    ANZSCO_CODE,
    Occupation,
    State,
    DATE_ADD(
        MAKEDATE(YEAR(STR_TO_DATE(Period, '%d/%m/%Y')), 1),
        INTERVAL (QUARTER(STR_TO_DATE(Period, '%d/%m/%Y')) - 1) * 3 MONTH
    ) AS Period,
    SUM(CAST(Job_Vacancies AS DECIMAL(15,3))) AS Job_Vacancies
FROM labour_market.jsa_internet_vacancies_state_monthly
GROUP BY
    Skill_Level,
    ANZSCO_CODE,
    Occupation,
    State,
    DATE_ADD(
        MAKEDATE(YEAR(STR_TO_DATE(Period, '%d/%m/%Y')), 1),
        INTERVAL (QUARTER(STR_TO_DATE(Period, '%d/%m/%Y')) - 1) * 3 MONTH
    );
SELECT * FROM labour_market.jsa_internet_vacancies_state_monthly;
ALTER TABLE `labour_market`.`jsa_internet_vacancies_state_monthly` 
DROP COLUMN `MyUnknownColumn`;
SELECT * FROM labour_market.jsa_internet_vacancies_state_monthly;
CREATE TABLE labour_market.abs_unemployment_industry_quarterly AS
    SELECT
    State_Industry,
    Industry,
    DATE_ADD(
        MAKEDATE(YEAR(STR_TO_DATE(Period, '%d/%m/%Y')), 1),
        INTERVAL (QUARTER(STR_TO_DATE(Period, '%d/%m/%Y')) - 1) * 3 MONTH
    ) AS eporting_quarter,
    ROUND(SUM(CAST(Unemployment AS DECIMAL(15,4))) * 1000, 2) AS Unemployment
FROM labour_market.abs_unemployment_industry_monthly
GROUP BY
    State_Industry,
    Industry,
    DATE_ADD(
        MAKEDATE(YEAR(STR_TO_DATE(Period, '%d/%m/%Y')), 1),
        INTERVAL (QUARTER(STR_TO_DATE(Period, '%d/%m/%Y')) - 1) * 3 MONTH
    );
SELECT
    State_Industry,
    Industry,
    DATE_ADD(
        MAKEDATE(YEAR(STR_TO_DATE(Period, '%d/%m/%Y')), 1),
        INTERVAL (QUARTER(STR_TO_DATE(Period, '%d/%m/%Y')) - 1) * 3 MONTH
    ) AS eporting_quarter,
    ROUND(SUM(CAST(Unemployment AS DECIMAL(15,4))) * 1000, 2) AS Unemployment
FROM labour_market.abs_unemployment_industry_monthly
GROUP BY
    State_Industry,
    Industry,
    DATE_ADD(
        MAKEDATE(YEAR(STR_TO_DATE(Period, '%d/%m/%Y')), 1),
        INTERVAL (QUARTER(STR_TO_DATE(Period, '%d/%m/%Y')) - 1) * 3 MONTH
    );
SELECT * FROM labour_market.abs_unemployment_industry_monthly;
CREATE TABLE labour_market.abs_job_vacancies_industry_quarterly_improved AS
SELECT
    Industry,
    Frequency,
    Collection_Month,
    Series_Start,
    Series_End,
    Series_ID,
    DATE_ADD(
        MAKEDATE(YEAR(STR_TO_DATE(Period, '%d/%m/%Y')), 1),
        INTERVAL (QUARTER(STR_TO_DATE(Period, '%d/%m/%Y')) - 1) * 3 MONTH
    ) AS reporting_quarter,
   ROUND( CAST(Job_Vacancies AS DECIMAL(15,3)) * 1000,0) AS Job_Vacancies
FROM labour_market.abs_job_vacancies_industry_quarterly;
SELECT
    Industry,
    Frequency,
    Collection_Month,
    Series_Start,
    Series_End,
    Series_ID,
    DATE_ADD(
        MAKEDATE(YEAR(STR_TO_DATE(Period, '%d/%m/%Y')), 1),
        INTERVAL (QUARTER(STR_TO_DATE(Period, '%d/%m/%Y')) - 1) * 3 MONTH
    ) AS reporting_quarter,
   ROUND( CAST(Job_Vacancies AS DECIMAL(15,3)) * 1000,0) AS Job_Vacancies
FROM labour_market.abs_job_vacancies_industry_quarterly;
SELECT
    Industry,
    Frequency,
    Collection_Month,
    Series_Start,
    Series_End,
    Series_ID,
    DATE_ADD(
        MAKEDATE(YEAR(STR_TO_DATE(Period, '%d/%m/%Y')), 1),
        INTERVAL (QUARTER(STR_TO_DATE(Period, '%d/%m/%Y')) - 1) * 3 MONTH
    ) AS reporting_quarter,
    CAST(Job_Vacancies AS DECIMAL(15,3)) * 1000 AS Job_Vacancies
FROM labour_market.abs_job_vacancies_industry_quarterly;
SELECT * FROM labour_market.abs_job_vacancies_industry_quarterly;
SELECT
    Industry,
    Frequency,
    Collection_Month,
    Series_Start,
    Series_End,
    Series_ID,
    DATE_ADD(
        MAKEDATE(YEAR(STR_TO_DATE(Period, '%d/%m/%Y')), 1),
        INTERVAL (QUARTER(STR_TO_DATE(Period, '%d/%m/%Y')) - 1) * 3 MONTH
    ) AS Period,
    CAST(Job_Vacancies AS DECIMAL(15,3)) * 1000 AS Job_Vacancies
FROM labour_market.abs_job_vacancies_quarterly;
SELECT * FROM labour_market.abs_job_vacancies_industry_quarterly;
ALTER TABLE `labour_market`.`abs_job_vacancies_quarterly` 
RENAME TO  `labour_market`.`abs_job_vacancies_industry_quarterly`;
SELECT * FROM labour_market.abs_job_vacancies_quarterly;
ALTER TABLE `labour_market`.`abs_job_vacancies_quarterly` 
DROP COLUMN `MyUnknownColumn`;
SELECT * FROM labour_market.abs_job_vacancies_quarterly;
SELECT * FROM labour_market.jsa_unemployment_state_quarterly;
CREATE TABLE labour_market.jsa_unemployment_state_quarterly AS
SELECT
    level_code,
    level_type,
    level_name,
    DATE_FORMAT(q.quarter_start, '%Y-%m-%d') AS reporting_date,
    AVG(CAST(REPLACE(population, ',', '') AS DECIMAL(15,2))) AS average_population,
    AVG(CAST(REPLACE(employment, ',', '') AS DECIMAL(15,2))) AS average_employment,
    AVG(CAST(REPLACE(unemployment_rate, '%', '') AS DECIMAL(8,4))) AS average_unemployment_rate,
    AVG(CAST(REPLACE(youth_unemployment_rate, '%', '') AS DECIMAL(8,4))) AS average_youth_unemployment_rate,
    AVG(CAST(REPLACE(`participation_rate(15+)`, '%', '') AS DECIMAL(8,4))) AS average_participation_rate,
    AVG(CAST(REPLACE(`employment_population_ratio(15-64)`, '%', '') AS DECIMAL(8,4))) AS average_employment_population_ratio
FROM (
    SELECT
        level_code,
        level_type,
        level_name,
        population,
        employment,
        unemployment_rate,
        youth_unemployment_rate,
        `participation_rate(15+)`,
        `employment_population_ratio(15-64)`,
        MAKEDATE(
            YEAR(STR_TO_DATE(series_date, '%Y-%m-%d')),
            1 + 3 * (QUARTER(STR_TO_DATE(series_date, '%Y-%m-%d')) - 1)
        ) AS quarter_start
    FROM labour_market.jsa_unemployment_state_monthly
) AS q
GROUP BY
    level_code,
    level_type,
    level_name,
    q.quarter_start;
SELECT
    level_code,
    level_type,
    level_name,
    DATE_FORMAT(q.quarter_start, '%Y-%m-%d') AS reporting_date,
    AVG(CAST(REPLACE(population, ',', '') AS DECIMAL(15,2))) AS average_population,
    AVG(CAST(REPLACE(employment, ',', '') AS DECIMAL(15,2))) AS average_employment,
    AVG(CAST(REPLACE(unemployment_rate, '%', '') AS DECIMAL(8,4))) AS average_unemployment_rate,
    AVG(CAST(REPLACE(youth_unemployment_rate, '%', '') AS DECIMAL(8,4))) AS average_youth_unemployment_rate,
    AVG(CAST(REPLACE(`participation_rate(15+)`, '%', '') AS DECIMAL(8,4))) AS average_participation_rate,
    AVG(CAST(REPLACE(`employment_population_ratio(15-64)`, '%', '') AS DECIMAL(8,4))) AS average_employment_population_ratio
FROM (
    SELECT
        level_code,
        level_type,
        level_name,
        population,
        employment,
        unemployment_rate,
        youth_unemployment_rate,
        `participation_rate(15+)`,
        `employment_population_ratio(15-64)`,
        MAKEDATE(
            YEAR(STR_TO_DATE(series_date, '%Y-%m-%d')),
            1 + 3 * (QUARTER(STR_TO_DATE(series_date, '%Y-%m-%d')) - 1)
        ) AS quarter_start
    FROM labour_market.jsa_unemployment_state_monthly
) AS q
GROUP BY
    level_code,
    level_type,
    level_name,
    q.quarter_start;
SELECT * FROM labour_market.jsa_unemployment_state_monthly;
CREATE TABLE labour_market.jsa_unemployment_state_monthly AS
SELECT * FROM labour_market.jsa_unemployment_nsw_monthly
UNION ALL
SELECT * FROM labour_market.jsa_unemployment_qld_monthly
UNION ALL
SELECT * FROM labour_market.jsa_unemployment_vic_monthly
UNION ALL
SELECT * FROM labour_market.jsa_unemployment_wa_monthly
UNION ALL
SELECT * FROM labour_market.jsa_unemployment_sa_monthly;
SELECT * FROM labour_market.jsa_unemployment_nsw_monthly
UNION ALL
SELECT * FROM labour_market.jsa_unemployment_qld_monthly
UNION ALL
SELECT * FROM labour_market.jsa_unemployment_vic_monthly
UNION ALL
SELECT * FROM labour_market.jsa_unemployment_wa_monthly
UNION ALL
SELECT * FROM labour_market.jsa_unemployment_sa_monthly;
SELECT * FROM labour_market.jsa_unemployment_nsw_monthly;
ALTER TABLE `labour_market`.`jsa_unemployment_wa_monthly` 
DROP COLUMN `MyUnknownColumn`;
ALTER TABLE `labour_market`.`jsa_unemployment_sa_monthly` 
DROP COLUMN `MyUnknownColumn`;
ALTER TABLE `labour_market`.`jsa_unemployment_qld_monthly` 
DROP COLUMN `MyUnknownColumn`;
SELECT * FROM labour_market.jsa_unemployment_nsw_monthly
UNION ALL
SELECT * FROM labour_market.jsa_unemployment_qld_monthly;
SELECT * FROM labour_market.jsa_unemployment_nsw_monthly
UNION ALL
SELECT * FROM labour_market.jsa_unemployment_qld_monthly
UNION ALL
SELECT * FROM labour_market.jsa_unemployment_vic_monthly
UNION ALL
SELECT * FROM labour_market.jsa_unemployment_wa_monthly
UNION ALL
SELECT * FROM labour_market.jsa_unemployment_sa_monthly;
SELECT * FROM labour_market.jsa_unemployment_qld_monthly;
SELECT * FROM labour_market.jsa_unemployment_nsw_monthly;
CREATE SCHEMA `labour_market`;
SELECT * FROM demo.0_unemployment_quarterly_VIC_NSW;
DROP TABLE `demo`.`0_unemployment_state_quarterly`;
CREATE TABLE demo.0_unemployment_state_quarterly AS
SELECT * FROM demo.0_unemployment_quarterly_QLD_SA_WA
UNION ALL 
SELECT * FROM demo.0_unemployment_quarterly_VIC_NSW;
SELECT * FROM demo.00_unemployment_state_quarterly;
ALTER TABLE `demo`.`unemployment_quarterly_VIC_NSW` 
RENAME TO  `demo`.`0_unemployment_quarterly_VIC_NSW`;
CREATE TABLE demo.0_unemployment_quarterly_QLD_SA_WA AS
SELECT * FROM demo.unemployment_qld_quarterly
UNION ALL
SELECT * FROM demo.unemployment_wa_quarterly
UNION ALL
SELECT * FROM demo.unemployment_sa_quarterly;
DROP TABLE `demo`.`unemployment_quarterly_pt2`;
SELECT * FROM demo.unemployment_quarterly_pt2;
SELECT * FROM demo.unemployment_quarterly_pt2;
DROP TABLE `demo`.`unemployment_quarterly_pt2`;
SELECT * FROM demo.unemployment_quarterly_pt2;
SELECT * FROM demo.unemployment_quarterly_pt2;
SELECT * FROM demo.unemployment_quarterly_VIC_NSW;
ALTER TABLE `demo`.`unemployment_quarterly_pt1` 
RENAME TO  `demo`.`unemployment_quarterly_VIC_NSW`;
SELECT * FROM demo.unemployment_quarterly_pt2;
SELECT * FROM demo.unemployment_quarterly_pt1;
DROP TABLE `demo`.`unemployment_monthly`;
SELECT * FROM demo.unemployment_monthly;
DROP TABLE `demo`.`unemployment_aus`;
DROP TABLE `demo`.`dim_industry_anzsic`;
SELECT * FROM demo.job_vacancies_by_occupation_state_monthly;
SELECT * FROM demo.dim_industry_anzsic;
DROP TABLE `demo`.`job_vac_industry`;
SELECT * FROM demo.job_vac_industry;
DROP TABLE `demo`.`job_vac_industry_series_id`;
SELECT * FROM demo.job_vac_industry_series_id;
DROP TABLE `demo`.`dim_occupation_anzsco`;

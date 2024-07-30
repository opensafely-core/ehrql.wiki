Type One Opt Outs (T1OO) are patients who have opted out of their information being shared outside a GP practice for purposes other than direct care. In addition to patients who have opted out, and are recorded as such in TPP, we also exclude a subset of patients for whom we do not have opt-out information, but who may have opted out elsewhere.  Specifically, patients who are not currently registered at a TPP practice may have gone on to record an opt-out at their subsequent (non-TPP) practice, and so we do not include them. However, if they have died before or at deregistration, and have not explicitly opted out, they can be included, as there is no possibility that they could have opted out elsewhere.

Due to delays in the flow of information around the system, patients who have died can sometimes have their date of death recorded shortly after their practice registration end date is recorded. In order to be as cautious as possible, we do **not** include any patients who have a deregistration date after their date of death, even by one day.

The following is a record of the SQL used to determine the patients in the TPP database who can be _included_.
```
SELECT
  Patient.Patient_ID
FROM
  Patient
LEFT JOIN
  PatientsWithTypeOneDissent AS t1oo
ON
  Patient.Patient_ID = t1oo.Patient_ID
JOIN (
  -- find the last end date from the RegistrationHistory table for
  -- each patient (patients may have more than one registration entry) 
  SELECT
    Patient_ID, MAX(EndDate) AS MaxEndDate
    FROM
      RegistrationHistory
    GROUP BY
      Patient_ID
) AS reg
ON
  Patient.Patient_ID = reg.Patient_ID
WHERE
  -- exclude patients who we know have opted out
  t1oo.Patient_ID IS NULL
  AND (
    -- only include patients who are still registered, in case they opted out after deregistration
    reg.MaxEndDate = '9999-12-31T00:00:00'
    -- or patients who have deregistered, but died prior to or at deregistration, so we know
    -- they were still not opted out at the time of their death
    OR Patient.DateOfDeath <= reg.MaxEndDate
  )
```

The following table shows approximate counts of patients included with the above, conservative exclusion of deregistered patients.  Previous discussions had considered allowing a short window of days in which deregistration after death was allowed (to take into account the delays in data flow). The final decision is NOT to allow such a window, but for completeness, counts of patients with 7, 14, and 28 day windows are also shown below. The SQL used to generate each count is included in footnotes.

||Count|Diff from previous row|
|-|-|-|
|All patients<sup>[1](#all-patients)</sup>|36,137,000||
|Patients excluding known T1OO<sup>[2](#excl-t1oo)</sup>|35,097,000|1,040,000|
|Patients excl T1OO and deregistrations except deaths up to 28 days after<sup>[3](#excl-t1oo-28)</sup>|28,999,000|6,098,000|
|Patients excl T1OO and deregistrations except deaths up to 14 days after<sup>[4](#excl-t1oo-14)</sup>|28,993,000|6,000|
|Patients excl T1OO and deregistrations except deaths up to 7 days after<sup>[5](#excl-t1oo-7)</sup>|28,989,000|4,000|
|**Patients excl T1OO and deregistrations except deaths on or before**<sup>[6](#excl-t1oo-0)</sup>|28,974,000|15,000|


#### SQL reference
<a name="all-patients">1: All patients</a>
```
SELECT
  COUNT(Patient.Patient_ID)
FROM
  Patient
```

<a name="excl-t1oo">2: Patients excluding known T1OO</a>
```
SELECT
  COUNT(Patient.Patient_ID)
FROM
  Patient
LEFT JOIN
  PatientsWithTypeOneDissent AS t1oo
WHERE
  t1oo.Patient_ID IS NULL
```

<a name="excl-t1oo-28">3: Patients excl T1OO and deregistrations except deaths within 28 days</a>
```
SELECT
  COUNT(Patient.Patient_ID)
FROM
  Patient
LEFT JOIN
  PatientsWithTypeOneDissent AS t1oo
ON
  Patient.Patient_ID = t1oo.Patient_ID
JOIN (
  SELECT
    Patient_ID, MAX(EndDate) AS MaxEndDate
    FROM
      RegistrationHistory
    GROUP BY
      Patient_ID
) AS reg
ON
  Patient.Patient_ID = reg.Patient_ID
WHERE
  t1oo.Patient_ID IS NULL
  AND (
    reg.MaxEndDate = '9999-12-31T00:00:00'
    OR (DATEDIFF(day, reg.MaxEndDate, Patient.DateOfDeath) <= 28)
  )
```

<a name="excl-t1oo-14">4: Patients excl T1OO and deregistrations except deaths within 14 days</a>
```
SELECT
  COUNT(Patient.Patient_ID)
FROM
  Patient
LEFT JOIN
  PatientsWithTypeOneDissent AS t1oo
ON
  Patient.Patient_ID = t1oo.Patient_ID
JOIN (
  SELECT
    Patient_ID, MAX(EndDate) AS MaxEndDate
    FROM
      RegistrationHistory
    GROUP BY
      Patient_ID
) AS reg
ON
  Patient.Patient_ID = reg.Patient_ID
WHERE
  t1oo.Patient_ID IS NULL
  AND (
    reg.MaxEndDate = '9999-12-31T00:00:00'
    OR (DATEDIFF(day, reg.MaxEndDate, Patient.DateOfDeath) <= 14)
  )
```

<a name="excl-t1oo-7">5: Patients excl T1OO and deregistrations except deaths within 7 days</a>
```
SELECT
  COUNT(Patient.Patient_ID)
FROM
  Patient
LEFT JOIN
  PatientsWithTypeOneDissent AS t1oo
ON
  Patient.Patient_ID = t1oo.Patient_ID
JOIN (
  SELECT
    Patient_ID, MAX(EndDate) AS MaxEndDate
    FROM
      RegistrationHistory
    GROUP BY
      Patient_ID
) AS reg
ON
  Patient.Patient_ID = reg.Patient_ID
WHERE
  t1oo.Patient_ID IS NULL
  AND (
    reg.MaxEndDate = '9999-12-31T00:00:00'
    OR (DATEDIFF(day, reg.MaxEndDate, Patient.DateOfDeath) <= 7)
  )
```

<a name="excl-t1oo-0">6: Patients excl T1OO and deregistrations except deaths on or before</a>

```
SELECT
  COUNT(Patient.Patient_ID)
FROM
  Patient
LEFT JOIN
  PatientsWithTypeOneDissent AS t1oo
ON
  Patient.Patient_ID = t1oo.Patient_ID
JOIN (
  SELECT
    Patient_ID, MAX(EndDate) AS MaxEndDate
    FROM
      RegistrationHistory
    GROUP BY
      Patient_ID
) AS reg
ON
  Patient.Patient_ID = reg.Patient_ID
WHERE
  t1oo.Patient_ID IS NULL
  AND (
    reg.MaxEndDate = '9999-12-31T00:00:00'
    OR Patient.DateOfDeath <= reg.MaxEndDate
  )
```

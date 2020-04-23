# Collection of Clients Not Approved
`_select SMS_R_SYSTEM.ResourceID, SMS_R_SYSTEM.ResourceType, SMS_R_SYSTEM.Name, SMS_R_SYSTEM.SMSUniqueIdentifier,`
`SMS_R_SYSTEM.ResourceDomainORWorkgroup, SMS_R_SYSTEM.Client from SMS_R_System`
`inner join SMS_G_System_COMPUTER_SYSTEM on SMS_G_System_COMPUTER_SYSTEM.ResourceID = SMS_R_System.ResourceId`
`where SMS_G_System_COMPUTER_SYSTEM.Name  not in (select SMS_R_System.Name`
`from SMS_R_System inner join SMS_G_System_WORKSTATION_STATUS on SMS_G_System_WORKSTATION_STATUS.ResourceID = SMS_R_System.ResourceId`
`where SMS_G_System_WORKSTATION_STATUS.LastHardwareScan >=  DateAdd(dd,-30,GetDate()))`

# Collection of Clients Requiring a Reboot
`select SMS_R_SYSTEM.ResourceID, SMS_R_SYSTEM.ResourceType, SMS_R_SYSTEM.Name, SMS_R_SYSTEM.SMSUniqueIdentifier,`
`SMS_R_SYSTEM.ResourceDomainORWorkgroup, SMS_R_SYSTEM.Client from SMS_R_System`
`inner join SMS_CM_RES_COLL_SMS00001 on SMS_CM_RES_COLL_SMS00001.ResourceId = SMS_R_System.ResourceId`
`where SMS_CM_RES_COLL_SMS00001.IsApproved= '2'`

# Collection of MECM clients waiting for another install to finish
`select SMS_R_SYSTEM.ResourceID, SMS_R_SYSTEM.ResourceType, SMS_R_SYSTEM.Name, SMS_R_SYSTEM.SMSUniqueIdentifier,`
`SMS_R_SYSTEM.ResourceDomainORWorkgroup, SMS_R_SYSTEM.Client from sms_r_system AS sms_r_system`
`inner join SMS_UpdateComplianceStatus as c on c.machineid=sms_r_system.resourceid where c.LastEnforcementMessageID = 3`

# All MECM clients with <1GB Disk Space
`select SMS_R_SYSTEM.ResourceID,SMS_R_SYSTEM.ResourceType,SMS_R_SYSTEM.Name,`
`SMS_R_SYSTEM.SMSUniqueIdentifier,SMS_R_SYSTEM.ResourceDomainORWorkgroup,`
`SMS_R_SYSTEM.Client from SMS_R_System inner join SMS_G_System_LOGICAL_DISK on SMS_G_System_LOGICAL_DISK.ResourceID = SMS_R_System.ResourceId`
`where SMS_G_System_LOGICAL_DISK.DeviceID = “C:” and SMS_G_System_LOGICAL_DISK.FreeSpace &lt;= 1000`

# All computer objects installed in the specific site "PS1"
`select SMS_R_SYSTEM.ResourceID, SMS_R_SYSTEM.ResourceType, SMS_R_SYSTEM.Name, SMS_R_SYSTEM.SMSUniqueIdentifier,`
`SMS_R_SYSTEM.ResourceDomainORWorkgroup, SMS_R_SYSTEM.Client from SMS_R_System`
`where SMS_R_System.ADSiteName = 'PS1' AND client=1`

# ALL SCCM 2007 R3 Clients
`select SMS_R_SYSTEM.ResourceID, SMS_R_SYSTEM.ResourceType, SMS_R_SYSTEM.Name, SMS_R_SYSTEM.SMSUniqueIdentifier,`
`SMS_R_SYSTEM.ResourceDomainORWorkgroup, SMS_R_SYSTEM.Client from SMS_R_System`
`where SMS_R_System.ClientVersion like “4.00.6487.2187″ or SMS_R_System.ClientVersion  like “4.00.6487.2157″`

# All computers WITHOUT a Configuration Manager Clients
`select SMS_R_SYSTEM.ResourceID, SMS_R_SYSTEM.ResourceType, SMS_R_SYSTEM.Name, SMS_R_SYSTEM.SMSUniqueIdentifier,`
`SMS_R_SYSTEM.ResourceDomainORWorkgroup, SMS_R_SYSTEM.Client`
`from SMS_R_System where SMS_R_System.Client is null`

# Collection based on OU (Change the OU to reflect your needs)
`select * from  SMS_R_System where LOWER(SMS_R_System.SystemOUName) = "domain.local/OU/OU"`

# Collection for all workstations
`select SMS_R_SYSTEM.ResourceID, SMS_R_SYSTEM.ResourceType, SMS_R_SYSTEM.Name, SMS_R_SYSTEM.SMSUniqueIdentifier,`
`SMS_R_SYSTEM.ResourceDomainORWorkgroup, SMS_R_SYSTEM.Client`
`from SMS_R_System where SMS_R_System.OperatingSystemNameandVersion like "%workstation%"`

# Collection of all Windows 10 Systems
`select SMS_R_SYSTEM.ResourceID, SMS_R_SYSTEM.ResourceType, SMS_R_SYSTEM.Name, SMS_R_SYSTEM.SMSUniqueIdentifier,`
`SMS_R_SYSTEM.ResourceDomainORWorkgroup, SMS_R_SYSTEM.Client from SMS_R_System`
`where SMS_R_System.OperatingSystemNameandVersion like "%workstation 6.3%"`

# Collection of all Windows Vista Systems
`select SMS_R_SYSTEM.ResourceID, SMS_R_SYSTEM.ResourceType, SMS_R_SYSTEM.Name, SMS_R_SYSTEM.SMSUniqueIdentifier,`
`SMS_R_SYSTEM.ResourceDomainORWorkgroup, SMS_R_SYSTEM.Client from SMS_R_System`
`where SMS_R_System.OperatingSystemNameandVersion like "%workstation 6.1%"`

# Collection of all Windows XP Systems
`select SMS_R_SYSTEM.ResourceID, SMS_R_SYSTEM.ResourceType, SMS_R_SYSTEM.Name, SMS_R_SYSTEM.SMSUniqueIdentifier,`
`SMS_R_SYSTEM.ResourceDomainORWorkgroup, SMS_R_SYSTEM.Client from SMS_R_System`
`where SMS_R_System.OperatingSystemNameandVersion like "%workstation 5.1%"`

#Collection of Computers Ending with Odd Number
`select SMS_R_SYSTEM.ResourceID,SMS_R_SYSTEM.ResourceType,`
`SMS_R_SYSTEM.Name,SMS_R_SYSTEM.SMSUniqueIdentifier,`
`SMS_R_SYSTEM.ResourceDomainORWorkgroup,`
`SMS_R_SYSTEM.Client from SMS_R_System`
`where SMS_R_System.Name like "%1"`
`or SMS_R_System.Name like "%3"`
`or SMS_R_System.Name like "%5"`
`or SMS_R_System.Name like "%7"`
`or SMS_R_System.Name like "%9"`

#Collection of Computer Ending with Even Number
`select SMS_R_SYSTEM.ResourceID,SMS_R_SYSTEM.ResourceType,`
`SMS_R_SYSTEM.Name,SMS_R_SYSTEM.SMSUniqueIdentifier,`
`SMS_R_SYSTEM.ResourceDomainORWorkgroup,`
`SMS_R_SYSTEM.Client from SMS_R_System`
`where SMS_R_System.Name like "%0"`
`or SMS_R_System.Name like "%2"`
`or SMS_R_System.Name like "%4"`
`or SMS_R_System.Name like "%6"`
`or SMS_R_System.Name like "%8"`


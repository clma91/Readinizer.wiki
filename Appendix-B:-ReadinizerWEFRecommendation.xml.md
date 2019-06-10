```xml
<?xml version="1.0" encoding="UTF-8"?>
<Subscription xmlns="http://schemas.microsoft.com/2006/03/windows/events/subscription">
    <SubscriptionId>Readinizer Recommendation</SubscriptionId>
    <SubscriptionType>SourceInitiated</SubscriptionType>
    <Description>Event logs which should be audited with the Windows Event Collector for a better lateral movement analysis. These log IDs are based on the bachelor thesis 'Readinizer' (spring term 2019 - C.M. and L.K.).</Description>
    <Enabled>true</Enabled>
    <Uri>http://schemas.microsoft.com/wbem/wsman/1/windows/EventLog</Uri>
    <ConfigurationMode>MinLatency</ConfigurationMode>
    <Delivery Mode="Push">
        <Batching>
            <MaxLatencyTime>30000</MaxLatencyTime>
        </Batching>
        <PushSettings>
            <Heartbeat Interval="3600000"/>
        </PushSettings>
    </Delivery>
    <Query>
        <![CDATA[
            <QueryList>
                <!-- Audit Kerberos Authentication Service -->
                <Query Id="0"><Select Path="Security">*[System[(EventID=4768 or EventID=4772)]]</Select></Query>
                
                <!-- Audit Kerberos Service Ticket Operations -->
                <Query Id="1"><Select Path="Security">*[System[(EventID=4769 or EventID=4770)]]</Select></Query>
                
                <!-- Audit Computer Account Management -->
                <Query Id="2"><Select Path="Security">*[System[(EventID=4741 or EventID=4742 or EventID=4743)]]</Select></Query>
                
                <!-- Audit Other Account Management Events -->
                <Query Id="3"><Select Path="Security">*[System[(EventID=4782 or EventID=4793)]]</Select></Query>

                <!-- Audit Security Group Management -->
                <Query Id="4"><Select Path="Security">*[System[(EventID=4731 or EventID=4732 or EventID=4733 or EventID=4734 or EventID=4735 or EventID=4764 or EventID=4799)]]</Select></Query>
                
                <!-- Audit User Account Management -->
                <Query Id="5"><Select Path="Security">*[System[(EventID=4720 or EventID=4722 or EventID=4723 or EventID=4724 or EventID=4725 or EventID=4726 or EventID=4738 or EventID=4740 or EventID=4765 or EventID=4766 or EventID=4767 or EventID=4780 or EventID=4781 or EventID=4794 or EventID=4798 or EventID=5376 or EventID=5377)]]</Select></Query>
                
                <!-- Audit Process Creation -->
                <Query Id="6"><Select Path="Security">*[System[(EventID=4688 or EventID=4696)]]</Select></Query>
                
                <!-- Audit Process Termination -->
                <Query Id="7"><Select Path="Security">*[System[(EventID=4689)]]</Select></Query>
                
                <!-- Audit Account Lockout -->
                <Query Id="8"><Select Path="Security">*[System[(EventID=4625)]]</Select></Query>
                
                <!-- Audit Group Membership -->
                <Query Id="9"><Select Path="Security">*[System[(EventID=4627)]]</Select></Query>
                
                <!-- Audit Logoff -->
                <Query Id="10"><Select Path="Security">*[System[(EventID=4634 or EventID=4647)]]</Select></Query>

                <!-- Audit Logon -->
                <Query Id="11"><Select Path="Security">*[System[(EventID=4624 or EventID=4648 or EventID=4675)]]</Select></Query>

                <!-- Audit Other Logon/Logoff Events -->
                <Query Id="12"><Select Path="Security">*[System[(EventID=4649 or EventID=4778 or EventID=4779 or EventID=4800 or EventID=4801 or EventID=4802 or EventID=4803 or EventID=5378 or EventID=5632 or EventID=5633)]]</Select></Query>
                
                <!-- Audit Special Logon -->
                <Query Id="13"><Select Path="Security">*[System[(EventID=4964 or EventID=4672)]]</Select></Query>

                <!-- Audit File Share -->
                <Query Id="14"><Select Path="Security">*[System[(EventID=5140 or EventID=5142 or EventID=5143 or EventID=5144 or EventID=5168)]]</Select></Query>

                <!-- Audit File System and Audit Kernel Object -->
                <Query Id="15"><Select Path="Security">*[System[(EventID=4656 or EventID=4658 or EventID=4660 or EventID=4663 or EventID=4664 or EventID=4985 or EventID=5051 or EventID=4670)]]</Select></Query>
                
                <!-- Audit Handle Manipulation -->
                <Query Id="17"><Select Path="Security">*[System[(EventID=4690)]]</Select></Query>

                <!-- Audit Other Object Access Events -->
                <Query Id="18"><Select Path="Security">*[System[(EventID=4671 or EventID=4691 or EventID=5148 or EventID=5149 or EventID=4698 or EventID=4699 or EventID=4700 or EventID=4701 or EventID=4702 or EventID=5888 or EventID=5889 or EventID=5890)]]</Select></Query>

                <!-- Audit Registry -->
                <Query Id="19"><Select Path="Security">*[System[(EventID=4657 or EventID=5039)]]</Select></Query>
                
                <!-- Audit SAM -->
                <Query Id="20"><Select Path="Security">*[System[(EventID=4661)]]</Select></Query>
                
                <!-- Audit Audit Policy Change -->
                <Query Id="21"><Select Path="Security">*[System[(EventID=4715 or EventID=4719 or EventID=4817 or EventID=4902 or EventID=4906 or EventID=4907 or EventID=4908 or EventID=4912 or EventID=4904 or EventID=4905)]]</Select></Query>
                
                <!-- Audit MPSSVC Rule-Level Policy Change  -->
                <Query Id="22"><Select Path="Security">*[System[(EventID=4944 or EventID=4945 or EventID=4946 or EventID=4947 or EventID=4948 or EventID=4949 or EventID=4950 or EventID=4951 or EventID=4952 or EventID=4953 or EventID=4954 or EventID=4956 or EventID=4957 or EventID=4958)]]</Select></Query>
                
                <!-- Audit Non Sensitive Privilege Use and Audit Sensitive Privilege Use -->
                <Query Id="23"><Select Path="Security">*[System[(EventID=4673 or EventID=4674)]]</Select></Query>
                
                <!-- Audit Security System Extension -->
                <Query Id="24"><Select Path="Security">*[System[(EventID=4610 or EventID=4611 or EventID=4614 or EventID=4622 or EventID=4697)]]</Select></Query>
                
                <!-- Audit System Integrity -->
                <Query Id="25"><Select Path="Security">*[System[(EventID=4612 or EventID=4615 or EventID=4618 or EventID=4816 or EventID=5038 or EventID=5056 or EventID=5062 or EventID=5057 or EventID=5060 or EventID=6281 or EventID=6410)]]</Select></Query>
                
                <!-- Clear Application Event Log -->
                <Query Id="26"><Select Path="System">*[System[Provider[@Name='Microsoft-Windows-Eventlog'] and Level=4 and EventID=104]]</Select></Query>		
                
                <!-- Clear Security Event Log -->
                <Query Id="27"><Select Path="Security">*[System[Provider[@Name='Microsoft-Windows-Eventlog'] and Level=4 and EventID=1102]]</Select></Query>
                
                <!-- Task Scheduler -->
                <Query Id="28"><Select Path="Application">*[System[(EventID=102 or EventID=106 or EventID=129 or EventID=200 or EventID=201)]]</Select></Query>
                
                <!-- Windows Remote Management -->
                <Query Id="29"><Select Path="Application">*[System[(EventID=6 or EventID=169)]]</Select></Query>
                
                <!-- System Events -->
                <Query Id="30"><Select Path="Application">*[System[(EventID=8222 or EventID=20001)]]</Select></Query>	
                
                <!-- Terminal Services - Local Session Manager -->
                <Query Id="31"><Select Path="Application">*[System[(EventID=21 or EventID=24)]]</Select></Query>
                
                <!-- Sysmon Event Logs -->
                <Query Id="32" Path="Microsoft-Windows-Sysmon/Operational"><Select Path="Microsoft-Windows-Sysmon/Operational">*</Select></Query>
            </QueryList>
        ]]>
    </Query>
    <ReadExistingEvents>false</ReadExistingEvents>
    <TransportName>HTTP</TransportName>
    <ContentFormat>RenderedText</ContentFormat>
    <Locale Language="en-US"/>
    <LogFile>ForwardedEvents</LogFile>
    <PublisherName>Microsoft-Windows-EventCollector</PublisherName>
    <AllowedSourceNonDomainComputers></AllowedSourceNonDomainComputers>
    <!-- If you have multiple domains, you have to get the identifiers of every domain connecting to your Windows Event Collector (WEC) and put them below. -->  
    <!-- The most simple way to do this is to make a new subscription from the GUI and export -> then copy the identifiers and import the new file. -->
    <!-- Export command: wecutil gs "subscriptionname" /f:xml > filename.xml -->
    <!-- Import command: wecutil cs filename.xml | Import command multiple subscriptions: for %f in (C:\path\to\your\subscriptions\*.xml) do  wecutil cs "%f" -->
    <!-- The SDDL below is just the well known identifiers for "Domain Users" and "Domain Computers" -->  
    <AllowedSourceDomainComputers>
        O:NSG:BAD:P(A;;GA;;;DC)(A;;GA;;;DD)S:
    </AllowedSourceDomainComputers>
</Subscription>
```
Core Registers NFs like UDM or HSS will have API access to coverage data statistics either based on adjacent PLMN knowledge or pre-fed information from UE or mobility patterns or predictive analysis by HPLMN. In this case the HPLMN HSS/UDM can enable the satellite access as Roaming profile and intimate the nearest / configured RAN who can delegate the UE for satellite access. This business model can help to charge the subscriber by network operator.

1.	Subscriber profile marked with support of satellite access with default setting. 
2.	Subscriber profile marked with support of satellite access during roaming.
3.	Storing the pre-fed routing data (Map), mobility pattern from UE or from operator as repository data in UDR/UDSF
4.	AF monitoring the coverage of UE or PLMN triggering the RAT change from TN to NTN.
5.	UDM accessing the Coverage data of subscriber via API [ we can use Nudsf / Nudr] when signaling related to subscriber is handling to trigger RAT change from TN to NTN.
6.	Priority for Lawful interception for satellite access when profile is modified.
     
     	Example use case in case of deterministic roaming or based on mobility pattern. 
When UE travels from Source X to Destination Y via bus or train, in between rural areas R have no coverage. But UE has fed the route details via secured application that communicated to mobile network, this route details will have mapping to coverage statistics. In last cell where the coverage is getting to degrade, we switch the UE from TN (Terrestrial Network == mobile tower) to NTN (Non-Terrestrial Network satellite), this is a service and have charging also

--
1.	Receiving a trigger from AF to switch UE from TN to NTN and vice versa based on coverage statistics to signal strength mapping, preferences.
2.	Estimating the cell at which handover can be triggered.
3.	Controlling the UE profile to reflect the usage of NTN in HPLMN and Roaming.
4.	A secured UE application driven assistance to network for handover and service continuity via controlled pre-fed route information selection.
5.	Providing a “satellite mode” in UE profile for on demand switch over to Satellite in case of emergency.
6.	Extended monitoring use cases of devices driven from CN as part of NTN.
7.	Creating RAT specific subscriber signaling contexts for analytics.

--
The main addressal of this idea is from core network side, which focusses on a specific AF (Application Function). This AF can be embedded in any NF, this application function uses SBI interface to communicate with Access network function and other core network functions.
The application function has business logic defined to get a route map data from UE application,
The application function has M: mapping details of PLMN and signal strength coverage and Load details of core network and access network. The M map also establishes a relation with route map fed from UE application.
The UE application can be realized as application software running in UE application space , example android application can interact with network services, it can utilize Connectivity Manager, CarrierConfigManager, TelephonyManager, DownloadManager, Network API for network information and management and data downloading in secured way.
This UE application is termed as Route Planner Application [ RP App].
This Application is hosted in operators network scope with secured access to network for downloading and executing.
The business logic in the application performs a real time machine learning to predict the suitable PLMN to handover the mobile access to satellite access.
The business logic also performs roaming dependent UE profile transformation to add capabilities for NTN (satellite) access based on subscription. This can be PLMN dependent, or cell ID based or RAN load based.
The business logic also creates a record in UDR with {RAT_type, lastRegTimeStamp, lastDeRegTimeStamp} specific to NTN attach. Such data sets can be utilized to estimate and predict the coverage of TN or use this data and decision to other handle UEs to switch the RAT.
The Business logic can modify the UE profile in HPLMN to provide restriction or no-restriction for satellite access and can extend the same to range of UE’s.
The Business logic triggers cancellation to other RAT due to handover with exact reason telling the previous RAT_Type in deregistration notification.
Example if the UE was previously attached to NR and if the Business logic trigger the handover to NTN
In a cell “c” where both NR and NTN access, the cell “c” is selected by the application function estimator to facility the session release in previous RAT with possibility that business logic trigger UDM +HSS to send cancellation to serving AMF / MME.
The application function can detect the mobility pattern of UE based on the periodic UE activity and decide to trigger handover from TN to NTN and vice versa.
The UE application can force the “satellite Mode” then such indication from serving node in signaling message like authentication or attach can trigger the AF to accept or reject the attach based on operator policies.
The AF can register set of UDM/HSS in NRF w.r.t specific RAT handling indicated in the signaling messages due to satellite access.
This triggering logic is applicable for 4G / 5G domain registers and serving nodes.


![image](https://github.com/KiranCS-17/NTN-to-TN-Mobility-Control/assets/23627285/6b27f997-1d5e-4181-9b91-8fb0ca0c450f)
1>	Satellite covering set of PLMNs.
2>	Satellite base station.
3>	UE that has both TN and NTN capabilities and secured application to enable “satellite mode.”
and fed map data.
4>	RAN tower [ NR, eUTRAN,]
5>	Access Network comprising of MME/AMF UPF
6>	Application functions that co-ordinates the handover and applies policies in HPLMN and vPLMN by influencing UE profile, based on RAT.
7>	Core Network [ HSS, UDM, HLR.]
8>	Application function using SBI interface towards Core network to trigger signaling related to deregistration, notifications.
9>	Application function using SBI interface towards Access network to delegate the RAT handover.
By determining that this is the suitable PLMN to trigger handover.
10>	Access Network to Core network signaling interface were registration, authentication, UE profile updates and deregistration messages flows.


Note: Application function realized as NF gets authorized via NEF who will trigger Core network function or Access Network Functions, this is not explicitly stated in further depictions but follows 3GPP method using NEF.
Below application is different from what is mentioned in prior art https://support.apple.com/en-in/HT213426
Apple's Emergency SOS via satellite is a feature available in iPhone 14, iPhone 14 Pro, iPhone 15 or iPhone 15 Pro that allows users to send emergency messages when they are out of cellular and Wi-Fi coverage areas. The feature utilizes satellite communication to connect users with emergency services even in remote or rural locations where traditional connectivity is unavailable. The feature is activated when a user attempts to call emergency services and the iPhone detects that there is no cellular or Wi-Fi coverage.
The main different to current idea when compared to Apple's Emergency SOS is 
•	We can use it for any calls normal / priority calls when no/weak coverage or in fPLMNs by early switching strategy to access network at best vPLMN.
•	The idea is both UE controlled, and network controlled which can create new business case for network operators.
![image](https://github.com/KiranCS-17/NTN-to-TN-Mobility-Control/assets/23627285/5f71c0c4-7b9a-4385-9251-3c12d69d0ea3)
In this phase the user downloads the RP App from the operator play store,
Either hovers on Map to select source and destination or manually enters the 
D1: source X and destination Y.
	  Use can input source X = his home 
		            Destination Y = office or hospital. (runtime changeable)
	   X and Y can span and cover PLMNs, border and different access type
	   D1 is the data in the about source and destination at runtime.
D2: User also enters selects one or many of Access Type.
	
Case 1: If only satellite is selected the selected Access = Satellite 
Case 2: If only RAN is selected the selected Access = NR or EUTRAN
Case 3: If Only “Network Preferred” RAN is selected the selected Access is determined by AF.
Case 4: if both case 1 and case 2 then selected Access Type is like case 3.
The ambiguity is resolved by operator settings and preferences for Access Type selection.
Default: case 3.

The AF gets this data D1 and D2 from Access network and builds the relation w.r.t PLMN and coverage statistics. The coverage stats are obtained from Analytics function or from Data collection servers in the network controlled by operator infra, this specific data set is called Cstat.(Coverage statistics )

Central servers in operator network that collect data from various collection points using network sensing, network probing (e.g., base stations, routers, switches). and MDT (Minimize Drive Test using Crowdsourcing Apps). data processing platforms and data analytics platforms are used to clean, normalize, and store the data and finally extract insights and index based on various key likes cellID, vplmn, etc.,
Even the NWDAF managed data [ Network Data Analytics Function] can be utilized via API calls 
AF can use Maximum likelihood estimation (MLE) as one option used for estimating the cell/PLMN that can trigger handover based on the data sets.
AF can also use Least Means Square (LMS) as an option to predict the cells where handover can be triggered. 
![image](https://github.com/KiranCS-17/NTN-to-TN-Mobility-Control/assets/23627285/5a2a382f-d567-491c-bab2-d3968b74c07e)
Secured application in UE, from operator play store I pre-feeds a "map" data from source X to destination Y, this X to Y has lot of intermediate points let’s call set C {C1, C2, C3…Cm} mapping to PLMN or Cell IDs or area codes and R {R1, .... Rn} which has no mobile coverage, and our application service has intelligence to provide NTN switch for this set R based on user and operator service agreements. 
![image](https://github.com/KiranCS-17/NTN-to-TN-Mobility-Control/assets/23627285/fe1a8668-75d8-4117-b8c5-02fddef3657e)
1.	UE is attaching to RAN (NR/eUTRAN) in any one of the PLMN mapping in set C either as part of roaming or initial attach.
2.	RAN sends message to access network MME/AMF 
3.	MME/AMF sends update location to UDM/HSS
4.	UDM/HSS sends query to UDR to access user profile.
5.	UDM/HSS gets response on subscriber profile.
6.	UDM queries AF to check if handover to satellite to be triggered by UE to provide seamless service.
7.	AF will access the UDR/UDSF to access the pre-fed route data in UDSF and access,
parameter related to set C {network load, signal strength, environmental situation like disaster, specific conditions of terminating user or terminating service like it’s not reachable via MN (Mobile Network) but via SATCOM, it needs to access a long-distance location for VR view for better experience etc.,}.
Though the PDN is not established yet, we use experiential data set as initial data that is built from other UEs who have already attached and leveraging services.
8.	AF gets the response from UDR/UDSF and executes the business logic to determine to trigger handover to satellite or still stay in terrestrial network.
We leverage existing API but new signaling indication UDM talks to AF via NEF as per 3GPP guideline.

9.	AF sends the indication to UDM/HSS, to trigger Access network via special indication that maps to NAS code that initiate handover.
10.	UDM/HSS sends the update location response with result code ACCESS_HANDOVER_TO_NTN
11.	MME/AMF maps ACCESS_HANDOVER_TO_NTN to specific NAS code which make UE application to switch over to NTN and sends to UE over NAS
12.	RAN sends UE handover message. 
13.	UE seamlessly prepare to transit to satellite network.
14.	UE also indicates to RAN that it can successfully transit to NTN.
15.	RAN notifies the same to Access node MME/AMF
16.	MME/AMF notifies HSS/UDM via notification message on successful NTN transition along with timestamp.
17.	UDM/HSS access the subscriber profile in UDR and gets the subscriber profile.
18.	UDM updates the UE profile with selectedRAT = NTN and timestamp and other data like cell ID 
19.	HSS/UDM sends notification response to AN MME / AMF.

Note: The CN can intimate the ACCESS_HANDOVER_TO_NTN to AN during
1.	Network operator driven UE profile modification to force UE(s) for NTN. 
2.	Network operator driven roaming profile rules, where existing provisioned UE profile may be changed based on RAT Type or based on PLMN or serving node and combinations criteria.
3.	As part of another signaling message due to different access selection like non3GPP access indicating handover or as part of IMS registration.
How the AF initiates the handover signaling when UE had already registered to the network?
This can happen due to administrative actions triggered by operator or explicit operation to send an update notification to serving node like in 4G sending IDR to MME using specific IDR flags or in 5G sending SDM notification to AMF.
In certain cases, it can be possible via another signaling events or via UE status monitoring or from statistical inspection of UE profiles in UDR,
We see the UE might be inactive example of Anatel case.
There´s been a tragical flood in a state in the south of Brazil and many people are still reported missing. So, Anatel wanted to know how the operators could try to locate the last known location of the people that are missing.?
Possible solution is to see the purged users and PLMN stats and trigger the UE to switch to NTN for possible remediation.
How does UE feed the pre-feed data to network application domain?

The UE will use IMS data channel service to store the pre-fed route data in UDSF, the UE application uses IMS APN. This is new method to store application data into USDF, the terminating user is defined by the secured UE application, the terminating user can be the AF.
The IMS data channel defined in 3GPP TS 26.114 [1] enhances the interactivity defined as the spectrum of activities, tasks, or processes that two people, or a person and a brand, can execute while using a data channel capable Multimedia Telephony Service for IMS (DCMTSI) client.
This data channel is highly flexible and can be used to carry any type of information between the User Equipment (UE) and the network or end to-end between UEs. It is based on the WebRTC data channel protocol stack as specified by the World Wide Web Consortium (W3C) and Internet Engineering Task Force (IETF).
Network-initiated Handover Logic 
![image](https://github.com/KiranCS-17/NTN-to-TN-Mobility-Control/assets/23627285/b4c76670-6672-4ac4-9d26-37c9a417b09a)
![image](https://github.com/KiranCS-17/NTN-to-TN-Mobility-Control/assets/23627285/f8d55ad7-6d62-4c44-9b0f-bb79847281e2)
Along with access network handover, the AF can drive decisions to re-select and handover data sessions from current SMF-UPF to new SMF-UPFs that are devised for NTN access. On change in access network from TN to NTN, the re-selection of SMF-UPF or re-selection of relevant subscription data from the UDM, can be triggered by the AF.

We request to prioritize this idea w.r.t CN application that can influence the UE and roaming conditions of UE, that has business cases involved. This idea is specific to NTN. NTN cannot be just treated as simply other RAT, even if such assumption is there within community or group, we express our understanding based on studies considering below factors.
1.	Country Regulations that impose not all users can avail this facility (Cross border regulation)
2.	PLMN selection and VPLMN capabilities. [ just power / signal strength is not enough criteria to hand over, when network operator policies’ the access handover]
3.	For public safety roaming there needs a mass switch over to satellite which can be enforced by UE application or make "Satellite Mode" in handset both UE driven, or network driven. [ in contrast to Emergency Domestic Roaming]
4.	Some PLMNs are overloaded with other RAT traffic. Simply imposing handover can amplify the signaling traffic with other UE based prior arts.
5.	Wi-Fi to Satellite handover cannot come for free for same MSISDN this is new capability that this idea can extend to.

Detectability
An application in UE, and application function embedded in any CN or AN that performs handover decision, user experiencing seamless handover during deterministic roaming and based on mobility patterns and specific conditions of terminating user or service.



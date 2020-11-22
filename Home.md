# QUnionize
## Problem

To set up a Works Council (Betriebsrat), a collective should elect some number of its members, depending on amount of workers. 

To make an election, some minimum of workers who agree to unionize has to be achieved.

The issue is that bosses tend to prevent Works Council elections by preventive firing of organizers. 
How can we:

* keep organizers unknown to the point when elections are announced?
* verify organizers for being real workers and not management/HR people

Proposed Solution:

1. an App storing users KeyPair to login in the system and to mark other users as verified
2. a service for mapping users to companies/locations, tracking existing organizers and their verification level

# Sequences
`
@startuml
title Getting Workplace Report
actor User
User -> UserApp: start App
User -> UserApp : open in search mode
UserApp -> Server : do auth
Server -> UserApp : give Auth token
UserApp -> Server : /getStats
Server -> DB : lookup for UUID's by users (CompanyName, CompanyAddress)
Server -> DB : lookup for Signatures for each found UUID
DB -> Server : [(UUID, {Signature})]
Server -> UserApp : (Number id registered colleagues, L1 count, L2 count)
UserApp -> User : show stats with links to possible legal options
@enduml
`

`
@startuml
title Level2 Verification
actor User 
actor Signer
User -> Signer: agree on identity check
note right
Signer must trust User
Signer must have Level2 
end note
Signer -> User : Ask to open app in Identification Mode
User -> UserApp : open identification flow
UserApp -> User : show UUID as QR Code
Signer -> SignerApp : scan QR Code
SignerApp -> Server : /getUser/UUID
Server -> SignerApp : (UUID, Public Key, CompanyName, CompanyAddress)
Signer -> Signer : check that details match
Signer -> SignerApp : confirm details
SignerApp -> SignerApp : generate RandomSequence
SignerApp -> SignerApp : encrypt RandomSequence on User's Public Key
SignerApp -> Signer : show EncPub(RandomSequence) as QR-Code
User -> UserApp : scan QR Code
UserApp -> UserApp : decrypt: DecPriv(EncPub(RandomSequence))
UserApp -> User : show as QR Code (RandomSequence')
Signer -> SignerApp : scan QR Code
SignerApp -> SignerApp : compare generated and received RandomSequences
SignerApp -> SignerApp : sign users Public Key
SignerApp -> Server : /registerSignature/UUID {Sig(PublicKey)}
Server -> Server : store (UUID, Sig) in the database
@enduml
`

`
@startuml
title Level1 Verification
actor User 
actor Signer
User -> Signer: provide ID, labour contract, etc.
note right
Signer must be Union Official
end note
Signer -> Signer : perform background checks, vetting
Signer -> User : Ask to open app in Identification Mode
User -> UserApp : open identification flow
UserApp -> User : show UUID as QR Code
Signer -> SignerApp : scan QR Code
SignerApp -> Server : /getUser/UUID
Server -> SignerApp : (UUID, Public Key, CompanyName, CompanyAddress)
Signer -> Signer : check that details match
Signer -> SignerApp : confirm details
SignerApp -> SignerApp : generate RandomSequence
SignerApp -> SignerApp : encrypt RandomSequence on User's Public Key
SignerApp -> Signer : show EncPub(RandomSequence) as QR-Code
User -> UserApp : scan QR Code
UserApp -> UserApp : decrypt: DecPriv(EncPub(RandomSequence))
UserApp -> User : show as QR Code (RandomSequence')
Signer -> SignerApp : scan QR Code
SignerApp -> SignerApp : compare generated and received RandomSequences
SignerApp -> SignerApp : sign users Public Key
SignerApp -> Server : /registerSignature/UUID {Sig(PublicKey)}
Server -> Server : store (UUID, Sig) in the database
@enduml
`

`
@startuml
title Registration on first use
actor User
User -> Application : start
Application -> User : Please register
User -> Application : (Company Name, Company Address)
Application -> Server : /createUser
Server -> Application : UUID
note right
UUID is unique
end note
Application -> Application : Generate (PublicKey, PrivateKey)
Application -> Application : Store (UUID, PublicKey, PrivateKey)
Application -> Server : POST /registerUser/UUID (Public Key, Company Name, Address)
@enduml
`

`
@startuml
title Registratio on first use
actor User
User -> Application : start
Application -> User : Please register
User -> Application : (Company Name, Company Address)
Application -> Server : /createUser
Server -> Application : UUID
note right
UUID is unique
end note
Application -> Application : Generate (PublicKey, PrivateKey)
Application -> Application : Store (UUID, PublicKey, PrivateKey)
Application -> Server : POST /registerUser/UUID (Public Key, Company Name, Address)
@enduml
`
# UCF-CECS: Research Paper #2
## Securing Record Communications TSEC/KW-26

## 1. Introduction

At a time when security and confidentiality were of upmost importance, entered the beginning of the TSEC/WK-26. Created by the newly formed NSA, the first mass produced encryption using an electronic system was developed mainly for governmental secrecy. The WK-26 made an important leap away from the rotor machines and the massive waste of paper tapes to the electronic keystream generation. The report from Melville Klein shows a detailed story of the WK-26 and how the needs for secure network transmission changed the cryptographic engineering field forever.

## 2. History of Development

### Sponsor/creator identification

Seeing a need for higher security, the Armed Forces Security Agency took on the responsibility in 1949 with the NSA or National Security Agency taking the responsibility after their creation in 1952. Seeing a need for advanced encryption of the teletypewriter, Howard Barlow began development.

### Motivation

After world war 2 which ended in 1945, the U.S. department of defense noticed the huge national security threat of the current system. The 5-UCO (British), and the SIGTOT (American) required huge amounts of one-time key tapes that needed continuous creation, transportation, accounting, and then destruction in order to have security at all times. Because of this, they were motivated to create a low cost, electronic system that worked with the current communications networks and limited “operational bottlenecks” while also staying highly secure.

### Technology selection rationale

During the 1950s, the most widely used digital system technology were vacuum tubes, since transistors were still developing. NSA developed their first “breadboard” model using vacuum tubes with the help of Vern Zeigler, Joe Hannan, and a couple of Army technicians. Because of the high power need of the vacuum tubes and low reliability, the NSA looked to the Burroughs Corporation to use Bi-Stable Magnetic Elements, or BIMAG’s toroidal cores. These were useful in being more reliable as well as reducing power consumption to preform binary logic and to shift registers.

## 3. General Characteristics

### Technical specifications (key management, encryption algorithm, hardware architecture)

The key management system used a CFD (Common Fill Device) that Charles Napier designed. It used a electronic card reader that took in punched IBM card with 45 columns of round holes. This was the daily crypto-variable that was destroyed immediately after use. While the encryption algorithm for the early breadboard used a Koken algorithm with free running TTY input, the final design from Burroughs used a Fibonacci shift register motion where the text was combined with the keystream with Vernam’s modulo2. The physical hardware system was not very small, using over 800 BIMAG magnetic cores on top of multilayer circuit boards, and around 50 vacuum tube circuits.

### Performance characteristics

Because of the slow internal clock rate under 5kHz, the vacuum tube pentodes that were running the BIMAG parts were pushed to their design limitations. The hardware had high power consumption of 1 kW, mainly from the vacuum tubes that ensured capability with different communication configurations. On top of that, the system generated TFS (Continuous Flow Security) to hide communications while being fully synchronous.

## 4. Usage Domains

### CRITICOMM network

This device was used to serve as the primary “point-to-point” encryptor for the CRITICOMM network, which the JCS (Joint Chiefs of Staff) used to help the SIGINT project.

### AUTODIN trunks

At the start of the DCA (Defense Communications Agency), the KW-26 was used as the base encryption device for securing high level AUTODIN trunks.

### Navy shore facilities and shipboard use

Because the machine was widely adopted in the NAVY, the device was made heavy duty in order to survive the harsh conditions and environments while still running even after the jolts of massive 16 inch artillery fire.

### Army, Air Force tactical point-to-point service

Both of these branches, the Army and the Air Force, used the machine for encrypting point-to-point circuits, robust store-and-forward messaging networks, and even tactical torn tape services.

### CIA and State Department point-to-point

The intelligence along with diplomatic areas used the device widely to uphold isolated, very secure fixed-plant point-to-point services around the world.

## 5. Lifecycle and Legacy

### Development timeline (1953-1957 initial production)

The earliest phase of development started in 1953 when the PFP (Request For Proposal) was given to the Burroughs Corporation. In 1954, the vacuum tube concept was being tested by TCOM, with the delivery of the BIMAG engineering models in 1955. In the final developing models, they overcame some ceramic capacitor issues finally started the deliveries to customers in 1957. From start to finish, the project took about 4 years from when the contract was handed out to when the production began.

### Service duration (over 25 years through mid-1980s)

In 1957, the initial production of machines was about 1,500 units, with later orders going over 14,000 units total. The complete duration of service of 25 years reached though the peak of the cold war with decommissioning the last machines in the mis-1980’s

### Successor systems (KG-84)

From the end of the KW-26, the vacuum tube along with the magnetic core technology were replaced by the KG-84 which used a advanced solid state data encryptor instead. The decommissioning process of the KW-26 lasted for multiple years with strict NSA instructions. Specific components such as the printed circuit board traces and the CFD part had to be sent to the IAD (Information Assurance Directorate) for destruction. These parts in particular could reveal the combining and cryto logic used in the machine and had to be securely deconstructed. The parts that weren’t sensitive or classified such as the chassis, interfaces, and power supplies were melted down as scrap.

## 6. Critical Analysis

### Lessons learned from multi-user requirements

During the 1950s, a process know for a multi user requirement did not include a consistent decision authority in the DOD and intelligence areas. Because of this, the multi user KW-26 required a huge amount of changes during development. While mainly intended as a limited mode fixed-plant device, the developers changed hardware to include complex operational demands. These demands included 16 inch artillery fire on ships, slow speed transoceanic DC cables, and also mechanical repeaters. The NSA was able to learn that the developers need a high understanding of user environments to consider certain design aspects, while also learning that the trade from R/D to the production engineering side should be closer to a “build to print” process. Because of the heavy requirements, the NSA learned of an availability vulnerability where high frequency radio links when atmospheric path troubles often created Cryptographic synchronization loss. This is one of the lessons that led to the Transmission Delay Compensator where operators could manually change line delays to keep link availability at least 90 percent of time without fully restarting the station.

### Impact on modern COMSEC practices

The KW-26 greatly changed the military and also strategic areas by showing how big scaled completely electronic on-line encryption could be a reliable way to improve and optimize the telecommunication network performance. The KW-26 created a precedent for all the modern COMSEC techniques from completing the 3 pillars of the CIA triad. By creating a good traffic flow security, confidentiality was increased through the constant transmitted signals to hide communications. Because of the completely synchronous on-line operations, Integrity was improved from the break of synchronization and alert to the operators when enemies tried to disrupt data. The transition from vacuum tubes to the Bi-Stable Magnetic Elements, availability was improved as the logic cores showed that the electronic systems could withstand military environments. From replacing the manual key logs to the common fill device reader, they defined the basic components for automated key management and continuous data stream protections that is still use in technologies today.

## References

> Klein, Melville. *Securing Record Communications: The TSEC/KW-26.* National Security Agency: Center for Cryptologic History.

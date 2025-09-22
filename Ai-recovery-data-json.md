# Anaheim

**Adresse :** FV9aAVcF157mf2mKn9BiU9LDCkxuTwsD9wU6BdcDRv6R  
**Version :** 0.2.0  
**Spec :** 0.1.0  
**Description :** Created with Anchor — Anaheim core + Liquidity Mining & Timelock LP for R=3.57/SOL

## Sommaire du programme principal
- Ajout : mining SOL → ajout LP Raydium R=3.57/SOL avec verrouillage ≥ 3 mois
- Matching 1:1 en valeur de R=3.57 (mint/treasury) + bonus selon plan (3,6,9,12,18,24 mois)

## Instructions

### Gestion de compte
| Instruction | Discriminator | Comptes | Arguments |
|------------|---------------|--------|----------|
| close | [98,165,201,177,108,65,206,96] | anaheim (writable), payer (writable, signer) | - |
| createUser | [108,227,130,130,252,109,75,218] | userAccount (writable, signer), authority (writable, signer), systemProgram | username: string |
| createPost | [123,92,184,29,231,24,15,202] | postAccount (writable, signer), user (writable, signer), systemProgram | content: string |

### Opérations de compteur
| Instruction | Discriminator | Comptes | Arguments |
|------------|---------------|--------|----------|
| increment | [11,18,104,9,104,174,59,33] | anaheim (writable) | - |
| decrement | [106,227,168,59,248,27,150,101] | anaheim (writable) | - |
| set | [198,51,53,241,116,29,126,194] | anaheim (writable) | value: u64 |

### Initialisation
| Instruction | Discriminator | Comptes | Arguments |
|------------|---------------|--------|----------|
| initialize | [175,175,109,31,13,152,155,237] | anaheim (writable, signer), payer (writable, signer), systemProgram | - |

### Gestion des pools et plans
| Instruction | Discriminator | Comptes | Arguments |
|------------|---------------|--------|----------|
| setPoolConfig | [41,5,210,134,7,91,22,199] | authority (signer), poolConfig (writable, PDA), r357Mint, r357Treasury (writable), pythOrSwitchboardPrice (optional), raydiumProgram, ammId, ammAuthority, lpMint, ammOpenOrders (optional), ammTargetOrders (optional), coinVault, pcVault | minLockMonths: u8, feeBpsOnEmergencyUnlock: u16 |
| setPlans | [77,152,9,200,31,90,244,11] | authority (signer), poolConfig (writable, PDA) | plans: vec<LockPlan> |

### Dépôt et retrait
| Instruction | Discriminator | Comptes | Arguments |
|------------|---------------|--------|----------|
| depositMiningAndLock | [12,201,33,49,88,147,20,199] | poolConfig (writable, PDA), lockPosition (writable, PDA), user (signer, writable), userSolSource (writable), userR357Ata (writable), r357Mint (writable), r357Treasury (writable), lpMint (writable), userLpAta (writable), pythOrSwitchboardPrice (optional), raydiumProgram, ammId, ammAuthority, ammOpenOrders (optional), ammTargetOrders (optional), coinVault (writable), pcVault (writable), tokenProgram, associatedTokenProgram (optional), systemProgram, rent (optional) | planMonths: u16, solAmountLamports: u64, minLpOut: u64, nonce: u64 |
| claimAfterMaturity | [200,17,55,120,9,44,231,5] | poolConfig (PDA), lockPosition (writable), user (signer, writable), userLpAta (writable), userR357Ata (writable), r357Mint (writable), r357Treasury (writable), tokenProgram | - |
| emergencyUnlockWithPenalty | [33,244,199,10,88,1,90,177] | poolConfig (writable, PDA), lockPosition (writable), user (signer, writable), penaltyCollector (writable), tokenProgram | - |

## Comptes
- anaheimAccount : [26,253,236,239,22,181,47,158]  
- postAccount : [85,236,139,84,240,243,196,23]  
- userAccount : [211,33,136,16,186,110,242,127]  
- poolConfig : [71,10,144,222,3,199,11,60]  
- lockPosition : [129,44,5,210,7,201,88,2]  

## Types de données
**AnaheimAccount**
- authority : pubkey  
- count : u64  
- value : u8  

**PostAccount**
- content : string  
- author : pubkey  
- timestamp : i64  

**UserAccount**
- name : string  
- userAuthority : pubkey  

**LockPlan**
- months : u16  
- bonusR357Bps : u16  

**PoolConfig**
- authority : pubkey  
- r357Mint : pubkey  
- r357Treasury : pubkey  
- pythOrSwitchboardPrice : Option<pubkey>  
- raydiumProgram : pubkey  
- ammId : pubkey  
- ammAuthority : pubkey  
- lpMint : pubkey  
- coinVault : pubkey  

## Erreurs
| Code | Nom | Message |
|------|-----|---------|
| 6000 | alreadyVoted | User has already voted |
| 6001 | invalidContent | Invalid content |
| 6002 | contentTooLong | Content too long |
| 6003 | usernameTooLong | Username too long |
| 6004 | invalidUsername | Invalid username |
| 6005 | usernameTooShort | Username too short dude! |
| 6006 | overflow | Overflow occurred |
| 6007 | underflow | Underflow occurred |
| 6008 | usernameExists | Username already exists |
| 6009 | unauthorized | Unauthorized action |
| 6010 | invalidAuthority | Invalid authority on post |
| 6100 | planTooShort | Plan en dessous du minimum autorisé |
| 6101 | planNotFound | Plan introuvable |
| 6102 | priceUnavailable | Prix non disponible |
| 6103 | slippageExceeded | Slippage max dépassé |
| 6104 | lockNotMatured | Période de lock non terminée |

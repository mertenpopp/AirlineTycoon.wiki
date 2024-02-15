 Auftrag.cpp        |  942 +++++++++++++++++++++++++++++++++++++++++
 BotHelper.cpp      |  420 ++++++++++++++++++
 BotHelper.h        |   34 ++
 BotPlaner.cpp      |  516 +++++++++++++++++++++++
 BotPlaner.h        |  236 +++++++++++
 BotPlanerAlgo1.cpp |  251 +++++++++++
 BotPlanerAlgo2.cpp |  392 +++++++++++++++++
 Fracht.cpp         |  635 ++++++++++++++++++++++++++++
 GameMechanic.cpp   |  290 +++++++++++++
 GameMechanic.h     |   28 ++
 compat.h           |  331 +++++++++++++++
 compat_album.h     |  718 +++++++++++++++++++++++++++++++
 compat_global.cpp  |   80 ++++
 compat_global.h    |   66 +++
 compat_misc.cpp    | 1191 ++++++++++++++++++++++++++++++++++++++++++++++++++++
 compat_misc.h      |   34 ++
 defines.h          | 1025 ++++++++++++++++++++++++++++++++++++++++++++
 ker.cpp            |  106 +++++
 main.cpp           |   13 +
 19 files changed, 7308 insertions(+)

diff --git a/Auftrag.cpp b/Auftrag.cpp
new file mode 100644
index 0000000..0cd996d
--- /dev/null
+++ b/Auftrag.cpp
@@ -0,0 +1,942 @@
+//============================================================================================//============================================================================================
+// Auftrag.cpp : Routinen für die Aufträge die die Spieler haben
+//============================================================================================
+#include "compat.h"
+#include "compat_global.h"
+#include "compat_misc.h"
+
+SLONG PlayerMaxPassagiere = 90;
+SLONG PlayerMaxLength = 2000000;
+SLONG PlayerMinPassagiere = 90;
+SLONG PlayerMinLength = 2000000;
+
+void CalcPlayerMaximums(bool bForce = false);
+
+//--------------------------------------------------------------------------------------------
+// Berechnet, was für Aufträge der Spieler maximal annehmen kann:
+//--------------------------------------------------------------------------------------------
+void CalcPlayerMaximums(bool bForce) {
+    static SLONG LastHour = -1;
+
+    if (LastHour == Sim.GetHour() && !bForce) {
+        return;
+    }
+
+    LastHour = Sim.GetHour();
+
+    PlayerMaxPassagiere = 90;
+    PlayerMaxLength = 2000;
+    PlayerMinPassagiere = 2147483647;
+    PlayerMinLength = 2147483647;
+
+    for (SLONG c = 0; c < Sim.Players.AnzPlayers; c++) {
+        if ((Sim.Players.Players[c].IsOut == 0) && (Sim.Players.Players[c].Owner == 0 || Sim.Players.Players[c].Owner == 2)) {
+            PLAYER &qPlayer = Sim.Players.Players[c];
+
+            for (SLONG d = 0; d < qPlayer.Planes.AnzEntries(); d++) {
+                if (qPlayer.Planes.IsInAlbum(d) != 0) {
+                    if (qPlayer.Planes[d].MaxPassagiere + qPlayer.Planes[d].MaxPassagiereFC > PlayerMaxPassagiere) {
+                        PlayerMaxPassagiere = qPlayer.Planes[d].ptPassagiere;
+                    }
+
+                    if (qPlayer.Planes[d].ptReichweite > PlayerMaxLength) {
+                        PlayerMaxLength = qPlayer.Planes[d].ptReichweite;
+                    }
+
+                    if (qPlayer.Planes[d].MaxPassagiere + qPlayer.Planes[d].MaxPassagiereFC < PlayerMinPassagiere) {
+                        PlayerMinPassagiere = qPlayer.Planes[d].ptPassagiere;
+                    }
+
+                    if (qPlayer.Planes[d].ptReichweite < PlayerMinLength) {
+                        PlayerMinLength = qPlayer.Planes[d].ptReichweite;
+                    }
+                }
+            }
+        }
+    }
+
+    PlayerMaxLength *= 1000;
+    PlayerMinLength *= 1000;
+}
+
+//============================================================================================
+// CAuftrag::
+//============================================================================================
+// Konstruktor:
+//============================================================================================
+CAuftrag::CAuftrag(ULONG VonCity, ULONG NachCity, ULONG Personen, UWORD Date, SLONG Praemie, SLONG Strafe) {
+    CAuftrag::VonCity = VonCity;
+    CAuftrag::NachCity = NachCity;
+    CAuftrag::Personen = Personen;
+    CAuftrag::Date = Date;
+    CAuftrag::InPlan = 0;
+    CAuftrag::Praemie = Praemie;
+    CAuftrag::Strafe = Strafe;
+    CAuftrag::bUhrigFlight = FALSE;
+}
+
+//--------------------------------------------------------------------------------------------
+// Konstruktor:
+//--------------------------------------------------------------------------------------------
+CAuftrag::CAuftrag(ULONG VonCity, ULONG NachCity, ULONG Personen, UWORD Date) {
+    CAuftrag::VonCity = VonCity;
+    CAuftrag::NachCity = NachCity;
+    CAuftrag::Personen = Personen;
+    CAuftrag::Date = Date;
+    CAuftrag::InPlan = 0;
+    CAuftrag::Praemie = 100; //==>+<==
+    CAuftrag::Strafe = 100;
+    CAuftrag::bUhrigFlight = FALSE;
+}
+
+//--------------------------------------------------------------------------------------------
+// Konstruktor:
+//--------------------------------------------------------------------------------------------
+CAuftrag::CAuftrag(char *VonCity, char *NachCity, ULONG Personen, UWORD Date, SLONG Praemie, SLONG Strafe) {
+    CAuftrag::VonCity = Cities.GetIdFromName(VonCity);
+    CAuftrag::NachCity = Cities.GetIdFromName(NachCity);
+    CAuftrag::Personen = Personen;
+    CAuftrag::Date = Date;
+    CAuftrag::InPlan = 0;
+    CAuftrag::Praemie = Praemie;
+    CAuftrag::Strafe = Strafe;
+    CAuftrag::bUhrigFlight = FALSE;
+}
+
+//--------------------------------------------------------------------------------------------
+// Konstruktor:
+//--------------------------------------------------------------------------------------------
+CAuftrag::CAuftrag(char *VonCity, char *NachCity, ULONG Personen, UWORD Date) {
+    CAuftrag::VonCity = Cities.GetIdFromName(VonCity);
+    CAuftrag::NachCity = Cities.GetIdFromName(NachCity);
+    CAuftrag::Personen = Personen;
+    CAuftrag::Date = Date;
+    CAuftrag::InPlan = 0;
+    CAuftrag::Praemie = 100; //==>+<==
+    CAuftrag::Strafe = 100;
+    CAuftrag::bUhrigFlight = FALSE;
+}
+
+//--------------------------------------------------------------------------------------------
+// Legt Städte fest: (AreaType: 0=Europa-Europa, 1=Region-gleicher Region, 2=alles
+//--------------------------------------------------------------------------------------------
+void CAuftrag::RandomCities(SLONG AreaType, SLONG HomeCity, TEAKRAND *pRandom) {
+    SLONG TimeOut = 0;
+
+    do {
+        switch (AreaType) {
+        // Region-Gleiche Region:
+        case 0: {
+            SLONG Area = 1 + pRandom->Rand(4);
+
+            VonCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(Area, pRandom));
+            NachCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(Area, pRandom));
+        } break;
+
+            // Europa:
+        case 1:
+            VonCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(Cities[Sim.HomeAirportId].Areacode, pRandom));
+            NachCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(Cities[Sim.HomeAirportId].Areacode, pRandom));
+            switch (pRandom->Rand(2)) {
+            case 0:
+                VonCity = HomeCity;
+                break;
+            case 1:
+                NachCity = HomeCity;
+                break;
+            default:
+                hprintf("Auftrag.cpp: Default case should not be reached.");
+            }
+            break;
+
+            // Irgendwas:
+        case 2:
+            VonCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(pRandom));
+            NachCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(pRandom));
+            break;
+
+            // Die ersten Tage:
+        case 4:
+            VonCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(Cities[Sim.HomeAirportId].Areacode, pRandom));
+            NachCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(Cities[Sim.HomeAirportId].Areacode, pRandom));
+            switch (pRandom->Rand(2)) {
+            case 0:
+                VonCity = HomeCity;
+                break;
+            case 1:
+                NachCity = HomeCity;
+                break;
+            default:
+                hprintf("Auftrag.cpp: Default case should not be reached.");
+            }
+            break;
+        default:
+            hprintf("Auftrag.cpp: Default case should not be reached.");
+        }
+
+        TimeOut++;
+
+        if (VonCity < 0x1000000) {
+            VonCity = Cities.GetIdFromIndex(VonCity);
+        }
+        if (NachCity < 0x1000000) {
+            NachCity = Cities.GetIdFromIndex(NachCity);
+        }
+
+        if (TimeOut > 300 && VonCity != NachCity) {
+            break;
+        }
+    } while (VonCity == NachCity || (AreaType == 4 && Cities.CalcDistance(VonCity, NachCity) > 10000000));
+}
+
+//--------------------------------------------------------------------------------------------
+// Fügt einen neuen Auftrag ein:
+//--------------------------------------------------------------------------------------------
+void CAuftrag::RefillForLastMinute(SLONG AreaType, TEAKRAND *pRandom) {
+    SLONG TimeOut = 0;
+
+    // NetGenericSync (2000, AreaType);
+    // NetGenericSync (2001, pRandom->GetSeed());
+
+too_large:
+    RandomCities(AreaType, Sim.HomeAirportId, pRandom);
+
+    Date = UWORD(Sim.Date);
+    BisDate = Date;
+    InPlan = 0;
+
+    // Kopie dieser Formel auch bei Last-Minute
+    Praemie = ((CalculateFlightCostNoTank(VonCity, NachCity, 8000, 700)) + 99) / 100 * 130;
+    Strafe = Praemie / 2 * 100 / 100;
+
+    Praemie = Praemie * 5 / 4; // Last-Minute Zuschlag
+
+    SLONG Type = pRandom->Rand(100);
+
+    // Typ A = Normal, Gewinn möglich, etwas Strafe
+    if (Type >= 0 && Type < 50) {
+    }
+    // Typ B = Hoffmann, Gewinn möglich, keine Strafe
+    else if (Type >= 50 && Type < 60) {
+        Date++;
+        BisDate++;
+    }
+    // Typ C = Zeit knapp, viel Gewinn, viel Strafe
+    else if (Type >= 60 && Type < 80) {
+        Praemie *= 2;
+        Strafe = Praemie * 4;
+    }
+    // Typ D = Betrug, kein Gewinn möglich, etwas Strafe
+    else if (Type >= 80 && Type < 95) {
+        Praemie /= 2;
+    }
+    // Typ E = Glücksfall, viel Gewinn, keine Strafe
+    else if (Type >= 95 && Type < 100) {
+        Praemie *= 2;
+        Strafe = 0;
+    }
+
+    Type = pRandom->Rand(100);
+
+    if (Type == 0) {
+        Personen = 1;
+        Praemie = Praemie * 4;
+        Strafe = Praemie * 4;
+    } else if (Type < 15 || (Sim.Date < 4 && Type < 30) || (Sim.Date < 8 && Type < 20) || (Sim.Difficulty == DIFF_TUTORIAL && Type < 70)) {
+        Personen = 90;
+        Praemie = Praemie * 3 / 4;
+    } else if (Type < 40 || Sim.Difficulty == DIFF_TUTORIAL) {
+        Personen = 180;
+        /* Praemie bleibt gleich */
+    } else if (Type < 70) {
+        Personen = 280;
+        Praemie = Praemie * 5 / 4;
+    } else if (Type < 90) {
+        Personen = 340;
+        Praemie = Praemie * 6 / 4;
+    } else {
+        Personen = 430;
+        Praemie = Praemie * 7 / 4;
+    }
+
+    if (AreaType == 1) {
+        Praemie = Praemie * 3 / 2;
+    }
+    if (AreaType == 2) {
+        Praemie = Praemie * 8 / 5;
+    }
+
+    if ((SLONG(Personen) > PlayerMaxPassagiere || Cities.CalcDistance(VonCity, NachCity) > PlayerMaxLength) && TimeOut++ < 100) {
+        goto too_large;
+    }
+}
+
+//--------------------------------------------------------------------------------------------
+// Fügt einen neuen Auftrag ein:
+//--------------------------------------------------------------------------------------------
+void CAuftrag::RefillForReisebuero(SLONG AreaType, TEAKRAND *pRandom) {
+    SLONG TimeOut = 0;
+
+    // NetGenericSync (3000, AreaType);
+    // NetGenericSync (3001, pRandom->GetSeed());
+
+too_large:
+    RandomCities(AreaType, Sim.HomeAirportId, pRandom);
+
+    Personen = 180;
+    Date = UWORD(Sim.Date + 1 + pRandom->Rand(3));
+    BisDate = Date;
+    InPlan = 0;
+
+    // Kopie dieser Formel auch bei Last-Minute
+    Praemie = ((CalculateFlightCostNoTank(VonCity, NachCity, 8000, 700)) + 99) / 100 * 105;
+    Strafe = Praemie / 2 * 100 / 100;
+
+    if (pRandom->Rand(5) == 4) {
+        BisDate += ((pRandom->Rand(5)));
+    }
+
+    SLONG Type = pRandom->Rand(100);
+
+    // Typ A = Normal, Gewinn möglich, etwas Strafe
+    if (Type >= 0 && Type < 50) {
+    }
+    // Typ B = Hoffmann, Gewinn möglich
+    else if (Type >= 50 && Type < 60) {
+        Date = UWORD(Sim.Date);
+        BisDate = UWORD(Sim.Date + 4 + pRandom->Rand(3));
+    }
+    // Typ C = Zeit knapp, viel Gewinn, viel Strafe
+    else if (Type >= 70 && Type < 80) {
+        Praemie *= 2;
+        Strafe = Praemie * 2;
+        BisDate = Date = UWORD(Sim.Date + 1);
+    }
+    // Typ D = Betrug, kein Gewinn möglich, etwas Strafe
+    else if (Type >= 80 && Type < 95) {
+        Praemie /= 2;
+    }
+    // Typ E = Glücksfall, viel Gewinn, keine Strafe
+    else if (Type >= 95 && Type < 100) {
+        Praemie *= 2;
+        Strafe = 0;
+    }
+
+    Type = pRandom->Rand(100);
+
+    if (Type == 0) {
+        Personen = 2;
+        Praemie = Praemie * 4;
+        Strafe = Praemie * 4;
+    } else if (Type < 15 || (Sim.Date < 4 && Type < 30) || (Sim.Date < 8 && Type < 20) || (Sim.Difficulty == DIFF_TUTORIAL && Type < 70)) {
+        Personen = 90;
+        Praemie = Praemie * 3 / 4;
+    } else if (Type < 40 || Sim.Difficulty == DIFF_TUTORIAL) {
+        Personen = 180;
+        /* Praemie bleibt gleich */
+    } else if (Type < 70) {
+        Personen = 280;
+        Praemie = Praemie * 5 / 4;
+    } else if (Type < 90) {
+        Personen = 340;
+        Praemie = Praemie * 6 / 4;
+    } else {
+        Personen = 430;
+        Praemie = Praemie * 7 / 4;
+    }
+
+    if (AreaType == 1) {
+        Praemie = Praemie * 3 / 2;
+    }
+    if (AreaType == 2) {
+        Praemie = Praemie * 8 / 5;
+    }
+    if (Date != BisDate) {
+        Date = static_cast<UWORD>(Sim.Date);
+        Praemie = Praemie * 4 / 5;
+    }
+
+    if ((SLONG(Personen) > PlayerMaxPassagiere || Cities.CalcDistance(VonCity, NachCity) > PlayerMaxLength) && TimeOut++ < 100) {
+        goto too_large;
+    }
+}
+
+//--------------------------------------------------------------------------------------------
+// Fügt einen neuen Auftrag für den Spielbeginn ein:
+//--------------------------------------------------------------------------------------------
+void CAuftrag::RefillForBegin(SLONG AreaType, TEAKRAND *pRandom) {
+    SLONG TimeOut = 0;
+
+    // NetGenericSync (4000, AreaType);
+    // NetGenericSync (4001, pRandom->GetSeed());
+
+too_large:
+    do {
+        RandomCities(AreaType, Sim.HomeAirportId, pRandom);
+
+        VonCity = Sim.HomeAirportId;
+    } while (VonCity == NachCity || Cities.CalcDistance(VonCity, NachCity) > 5000000);
+
+    Date = UWORD(Sim.Date);
+    BisDate = UWORD(Sim.Date);
+    Personen = 90;
+    InPlan = 0;
+    Praemie = ((CalculateFlightCostNoTank(VonCity, NachCity, 8000, 700)) + 99) / 100 * 100;
+    Strafe = Praemie / 2 * 100 / 100;
+
+    SLONG Type = pRandom->Rand(100);
+
+    // Typ A = Normal, Gewinn möglich, etwas Strafe
+    if (Type >= 0 && Type < 50) {
+    }
+    // Typ B = Hoffmann, Gewinn möglich, keine Strafe
+    else if (Type >= 50 && Type < 60) {
+        BisDate = UWORD(Sim.Date + 6);
+    }
+    // Typ C = Zeit knapp, viel Gewinn, viel Strafe
+    else if (Type >= 70 && Type < 95) {
+        Praemie *= 2;
+        Strafe = Praemie * 2;
+        BisDate = UWORD(Sim.Date + 1);
+    }
+    // Typ E = Glücksfall, viel Gewinn, keine Strafe
+    else if (Type >= 95 && Type < 100) {
+        Praemie *= 2;
+        Strafe = 0;
+    }
+
+    if (AreaType == 1) {
+        Praemie = Praemie * 3 / 2;
+    }
+    if (AreaType == 2) {
+        Praemie = Praemie * 8 / 5;
+    }
+    if (Date != BisDate) {
+        Praemie = Praemie * 4 / 5;
+    }
+
+    TimeOut++;
+
+    if ((SLONG(Personen) > PlayerMaxPassagiere || Cities.CalcDistance(VonCity, NachCity) > PlayerMaxLength) && TimeOut < 80) {
+        goto too_large;
+    }
+
+    if ((SLONG(Personen) > PlayerMinPassagiere || Cities.CalcDistance(VonCity, NachCity) > PlayerMinLength) && TimeOut < 60) {
+        goto too_large;
+    }
+
+    if ((SLONG(Personen) > PlayerMaxPassagiere || Cities.CalcDistance(VonCity, NachCity) > PlayerMaxLength)) {
+        Strafe = 0;
+        Praemie = Praemie * 2;
+        Date = static_cast<UWORD>(Sim.Date);
+        BisDate = Date + 5;
+    }
+}
+
+//--------------------------------------------------------------------------------------------
+// Fügt einen neuen Auftrag für Uhrig ein:
+//--------------------------------------------------------------------------------------------
+void CAuftrag::RefillForUhrig(SLONG AreaType, TEAKRAND *pRandom) {
+    SLONG TimeOut = 0;
+
+    // NetGenericSync (5000, AreaType);
+    // NetGenericSync (5001, pRandom->GetSeed());
+
+too_large:
+    RandomCities(AreaType, Sim.HomeAirportId, pRandom);
+
+    Personen = 180;
+    Date = UWORD(Sim.Date + 1 + pRandom->Rand(3));
+    BisDate = Date;
+    InPlan = 0;
+
+    // Kopie dieser Formel auch bei Last-Minute
+    Praemie = ((CalculateFlightCostNoTank(VonCity, NachCity, 8000, 700)) + 99) / 100 * 115;
+    Strafe = Praemie / 2 * 100 / 100 * 2;
+
+    if (pRandom->Rand(5) == 4) {
+        BisDate += ((pRandom->Rand(5)));
+    }
+
+    SLONG Type = pRandom->Rand(100);
+
+    // Typ A = Normal, Gewinn möglich, etwas Strafe
+    if (Type >= 0 && Type < 50) {
+    }
+    // Typ B = Hoffmann, Gewinn möglich
+    else if (Type >= 50 && Type < 60) {
+        Date = UWORD(Sim.Date);
+        BisDate = UWORD(Sim.Date + 4 + pRandom->Rand(3));
+    }
+    // Typ C = Zeit knapp, viel Gewinn, viel Strafe
+    else if (Type >= 70 && Type < 80) {
+        Praemie *= 2;
+        Strafe = Praemie * 2;
+        BisDate = Date = UWORD(Sim.Date + 1);
+    }
+    // Typ D = Betrug, kein Gewinn möglich, etwas Strafe
+    else if (Type >= 80 && Type < 95) {
+        Praemie /= 2;
+    }
+    // Typ E = Glücksfall, viel Gewinn, keine Strafe
+    else if (Type >= 95 && Type < 100) {
+        Praemie *= 2;
+        Strafe = 0;
+    }
+
+    Type = pRandom->Rand(100);
+
+    if (Type == 0) {
+        Personen = 2;
+        Praemie = Praemie * 4;
+        Strafe = Praemie * 4;
+    } else if (Type < 15 || (Sim.Date < 4 && Type < 30) || (Sim.Date < 8 && Type < 20) || (Sim.Difficulty == DIFF_TUTORIAL && Type < 70)) {
+        Personen = 90;
+        Praemie = Praemie * 3 / 4;
+    } else if (Type < 40 || Sim.Difficulty == DIFF_TUTORIAL) {
+        Personen = 180;
+        /* Praemie bleibt gleich */
+    } else if (Type < 70) {
+        Personen = 280;
+        Praemie = Praemie * 5 / 4;
+    } else if (Type < 90) {
+        Personen = 340;
+        Praemie = Praemie * 6 / 4;
+    } else {
+        Personen = 430;
+        Praemie = Praemie * 7 / 4;
+    }
+
+    if (AreaType == 1) {
+        Praemie = Praemie * 3 / 2;
+    }
+    if (AreaType == 2) {
+        Praemie = Praemie * 8 / 5;
+    }
+    if (Date != BisDate) {
+        Date = static_cast<UWORD>(Sim.Date);
+        Praemie = Praemie * 4 / 5;
+    }
+
+    if ((SLONG(Personen) > PlayerMaxPassagiere || Cities.CalcDistance(VonCity, NachCity) > PlayerMaxLength) && TimeOut++ < 100) {
+        goto too_large;
+    }
+}
+
+//--------------------------------------------------------------------------------------------
+// Fügt einen neuen Auftrag für den Spielbeginn ein:
+//--------------------------------------------------------------------------------------------
+void CAuftrag::RefillForAusland(SLONG AreaType, SLONG CityNum, TEAKRAND *pRandom) {
+    SLONG TimeOut = 0;
+
+    TEAKRAND localRand;
+    localRand.SRand(pRandom->Rand());
+
+    if (CityNum < 0x1000000) {
+        CityNum = Cities.GetIdFromIndex(CityNum);
+    }
+
+too_large:
+
+    do {
+        VonCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(&localRand));
+        NachCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(&localRand));
+        switch (localRand.Rand(2)) {
+        case 0:
+            VonCity = CityNum;
+            break;
+        case 1:
+            NachCity = CityNum;
+            break;
+        default:
+            hprintf("Auftrag.cpp: Default case should not be reached.");
+        }
+    } while (VonCity == NachCity || (AreaType == 4 && Cities.CalcDistance(VonCity, NachCity) > 10000000));
+
+    Personen = 180;
+    Date = UWORD(Sim.Date + 1 + localRand.Rand(3));
+    BisDate = Date;
+    InPlan = 0;
+
+    // Kopie dieser Formel auch bei Last-Minute
+    Praemie = ((CalculateFlightCostNoTank(VonCity, NachCity, 8000, 700)) + 99) / 100 * 120;
+    Strafe = Praemie / 2 * 100 / 100;
+
+    if (localRand.Rand(5) == 4) {
+        BisDate += ((localRand.Rand(5)));
+    }
+
+    SLONG Type = localRand.Rand(100);
+
+    // Typ A = Normal, Gewinn möglich, etwas Strafe
+    if (Type >= 0 && Type < 50) {
+    }
+    // Typ B = Hoffmann, Gewinn möglich
+    else if (Type >= 50 && Type < 65) {
+        Date = UWORD(Sim.Date);
+        BisDate = UWORD(Sim.Date + 4 + localRand.Rand(3));
+    }
+    // Typ C = Zeit knapp, viel Gewinn, viel Strafe
+    else if (Type >= 65 && Type < 80) {
+        Praemie *= 2;
+        Strafe = Praemie * 2;
+        BisDate = Date = UWORD(Sim.Date + 1);
+    }
+    // Typ D = Betrug, kein Gewinn möglich, etwas Strafe
+    else if (Type >= 80 && Type < 95) {
+        Praemie /= 2;
+    }
+    // Typ E = Glücksfall, viel Gewinn, keine Strafe
+    else if (Type >= 95 && Type < 100) {
+        Praemie *= 2;
+        Strafe = 0;
+    }
+
+    // Type = pRandom->Rand (100);
+    Type = localRand.Rand(100);
+
+    if (Type == 0) {
+        Personen = 2;
+        Praemie = Praemie * 4;
+        Strafe = Praemie * 4;
+    } else if (Type < 15 || (Sim.Date < 4 && Type < 30) || (Sim.Date < 8 && Type < 20) || (Sim.Difficulty == DIFF_TUTORIAL && Type < 70)) {
+        Personen = 90;
+        Praemie = Praemie * 3 / 4;
+    } else if (Type < 40 || Sim.Difficulty == DIFF_TUTORIAL) {
+        Personen = 180;
+        /* Praemie bleibt gleich */
+    } else if (Type < 70) {
+        Personen = 280;
+        Praemie = Praemie * 5 / 4;
+    } else if (Type < 90) {
+        Personen = 340;
+        Praemie = Praemie * 6 / 4;
+    } else {
+        Personen = 430;
+        Praemie = Praemie * 7 / 4;
+    }
+
+    if (AreaType == 1) {
+        Praemie = Praemie * 3 / 2;
+    }
+    if (AreaType == 2) {
+        Praemie = Praemie * 8 / 5;
+    }
+    if (Date != BisDate) {
+        Date = static_cast<UWORD>(Sim.Date);
+        Praemie = Praemie * 4 / 5;
+    }
+
+    if ((SLONG(Personen) > PlayerMaxPassagiere || Cities.CalcDistance(VonCity, NachCity) > PlayerMaxLength) && TimeOut++ < 100) {
+        goto too_large;
+    }
+}
+
+//--------------------------------------------------------------------------------------------
+// Passt der Auftrag in ein Flugzeug von der Sorte?
+//--------------------------------------------------------------------------------------------
+BOOL CAuftrag::FitsInPlane(const CPlane &Plane) const {
+    if (Cities.CalcDistance(VonCity, NachCity) > Plane.ptReichweite * 1000) {
+        return (FALSE);
+    }
+    // if ((Cities.CalcDistance (VonCity, NachCity)/PlaneType.Geschwindigkeit+999)/1000+1+2>=24)
+    // if (Cities.CalcFlugdauer (VonCity, NachCity, PlaneType.Geschwindigkeit)>=24)
+    if (Cities.CalcFlugdauer(VonCity, NachCity, Plane.ptGeschwindigkeit) >= 24) {
+        return (FALSE);
+    }
+
+    return (TRUE);
+}
+
+//============================================================================================
+// CAuftraege::
+//============================================================================================
+// Fügt eine Reihe von neuen Aufträgen ein:
+//============================================================================================
+void CAuftraege::FillForLastMinute() {
+
+    CalcPlayerMaximums();
+
+    ReSize(6); // ex:10
+    FillAlbum();
+
+    SLONG c = 0;
+    for (auto &a : *this) {
+        a.RefillForLastMinute(c / 2, &Random);
+        c++;
+    }
+
+    if (Sim.Difficulty == DIFF_ATFS10 && Sim.Date >= 20 && Sim.Date <= 30) {
+        for (auto &a : *this) {
+            a.Praemie = 0;
+        }
+    }
+}
+
+//--------------------------------------------------------------------------------------------
+// Fügt einen neuen Auftrag ein:
+//--------------------------------------------------------------------------------------------
+void CAuftraege::RefillForLastMinute(SLONG Minimum) {
+    SLONG Anz = AnzEntries();
+
+    CalcPlayerMaximums();
+
+    ReSize(6); // ex:10
+    FillAlbum();
+
+    SLONG c = 0;
+    for (auto &a : *this) {
+        if (Anz <= 0) {
+            break;
+        }
+        if (a.Praemie == 0) {
+            a.RefillForLastMinute(c / 2, &Random);
+            Anz--;
+        }
+        c++;
+    }
+
+    for (auto &a : *this) {
+        if (Anz <= 0) {
+            break;
+        }
+        if (a.Praemie != 0) {
+            Minimum--;
+        }
+    }
+
+    c = 0;
+    for (auto &a : *this) {
+        if (Anz <= 0) {
+            break;
+        }
+        if (a.Praemie == 0 && Minimum > 0) {
+            a.RefillForLastMinute(c / 2, &Random);
+            Minimum--;
+        }
+        c++;
+    }
+
+    if (Sim.Difficulty == DIFF_ATFS10 && Sim.Date >= 20 && Sim.Date <= 30) {
+        for (auto &a : *this) {
+            a.Praemie = 0;
+        }
+    }
+}
+
+//--------------------------------------------------------------------------------------------
+// Fügt eine Reihe von neuen Aufträgen ein:
+//--------------------------------------------------------------------------------------------
+void CAuftraege::FillForReisebuero() {
+
+    CalcPlayerMaximums();
+
+    ReSize(6);
+    FillAlbum();
+
+    SLONG c = 0;
+    for (auto &a : *this) {
+        if (Sim.Date < 5 && c < 5) {
+            a.RefillForAusland(4, Sim.HomeAirportId, &Random);
+        } else if (Sim.Date < 10 && c < 3) {
+            a.RefillForAusland(4, Sim.HomeAirportId, &Random);
+        } else {
+            a.RefillForAusland(c / 2, Sim.HomeAirportId, &Random);
+        }
+        c++;
+    }
+
+    if (Sim.Difficulty == DIFF_ATFS10 && Sim.Date >= 20 && Sim.Date <= 30) {
+        for (auto &a : *this) {
+            a.Praemie = 0;
+        }
+    }
+}
+
+//--------------------------------------------------------------------------------------------
+// Fügt einen neuen Auftrag ein:
+//--------------------------------------------------------------------------------------------
+void CAuftraege::RefillForReisebuero(SLONG Minimum) {
+    SLONG Anz = AnzEntries();
+
+    // NetGenericSync (8000, Minimum);
+    // NetGenericSync (8001, Random.GetSeed());
+
+    CalcPlayerMaximums();
+
+    ReSize(6);
+    FillAlbum();
+
+    SLONG c = 0;
+    for (auto &a : *this) {
+        if (Anz <= 0) {
+            break;
+        }
+        if (a.Praemie == 0) {
+            if (Sim.Date < 5 && c < 5) {
+                a.RefillForAusland(4, Sim.HomeAirportId, &Random);
+            } else if (Sim.Date < 10 && c < 3) {
+                a.RefillForAusland(4, Sim.HomeAirportId, &Random);
+            } else {
+                a.RefillForAusland(c / 2, Sim.HomeAirportId, &Random);
+            }
+
+            Anz--;
+        }
+        c++;
+    }
+
+    for (auto &a : *this) {
+        if (Anz <= 0) {
+            break;
+        }
+        if (a.Praemie != 0) {
+            Minimum--;
+        }
+    }
+
+    c = 0;
+    for (auto &a : *this) {
+        if (Anz <= 0) {
+            break;
+        }
+        if (a.Praemie == 0 && Minimum > 0) {
+            if (Sim.Date < 5 && c < 5) {
+                a.RefillForAusland(4, Sim.HomeAirportId, &Random);
+            } else if (Sim.Date < 10 && c < 3) {
+                a.RefillForAusland(4, Sim.HomeAirportId, &Random);
+            } else {
+                a.RefillForAusland(c / 2, Sim.HomeAirportId, &Random);
+            }
+
+            Minimum--;
+        }
+        c++;
+    }
+
+    if (Sim.Difficulty == DIFF_ATFS10 && Sim.Date >= 20 && Sim.Date <= 30) {
+        for (auto &a : *this) {
+            a.Praemie = 0;
+        }
+    }
+}
+
+//--------------------------------------------------------------------------------------------
+// Fügt eine Reihe von neuen Aufträgen ein:
+//--------------------------------------------------------------------------------------------
+void CAuftraege::FillForAusland(SLONG CityNum) {
+
+    CalcPlayerMaximums();
+
+    ReSize(6); // ex:10
+    FillAlbum();
+
+    SLONG c = 0;
+    for (auto &a : *this) {
+        if (Sim.Date < 5 && c < 5) {
+            a.RefillForAusland(4, CityNum, &Random);
+        } else if (Sim.Date < 10 && c < 3) {
+            a.RefillForAusland(4, CityNum, &Random);
+        } else {
+            a.RefillForAusland(c / 2, CityNum, &Random);
+        }
+        c++;
+    }
+}
+
+//--------------------------------------------------------------------------------------------
+// Fügt einen neuen Auftrag ein:
+//--------------------------------------------------------------------------------------------
+void CAuftraege::RefillForAusland(SLONG CityNum, SLONG Minimum) {
+    SLONG Anz = min(AnzEntries(), AuslandsRefill[CityNum]);
+
+    CalcPlayerMaximums();
+
+    ReSize(6);
+    FillAlbum();
+
+    SLONG c = 0;
+    for (auto &a : *this) {
+        if (Anz <= 0) {
+            break;
+        }
+        if (a.Praemie == 0) {
+            if (Sim.Date < 5 && c < 5) {
+                a.RefillForAusland(4, CityNum, &Random);
+            } else if (Sim.Date < 10 && c < 3) {
+                a.RefillForAusland(4, CityNum, &Random);
+            } else {
+                a.RefillForAusland(c / 2, CityNum, &Random);
+            }
+
+            Anz--;
+        }
+        c++;
+    }
+
+    for (auto &a : *this) {
+        if (Anz <= 0) {
+            break;
+        }
+        if (a.Praemie != 0) {
+            Minimum--;
+        }
+    }
+
+    c = 0;
+    for (auto &a : *this) {
+        if (Anz <= 0) {
+            break;
+        }
+        if (a.Praemie == 0 && Minimum > 0) {
+            if (Sim.Date < 5 && c < 5) {
+                a.RefillForAusland(4, CityNum, &Random);
+            } else if (Sim.Date < 10 && c < 3) {
+                a.RefillForAusland(4, CityNum, &Random);
+            } else {
+                a.RefillForAusland(c / 2, CityNum, &Random);
+            }
+
+            Minimum--;
+        }
+        c++;
+    }
+
+    AuslandsRefill[CityNum] = 0;
+}
+
+//--------------------------------------------------------------------------------------------
+// Returns the number of open Order flights which are due today:
+//--------------------------------------------------------------------------------------------
+SLONG CAuftraege::GetNumDueToday() {
+    SLONG c = 0;
+    SLONG Anz = 0;
+
+    for (c = 0; c < AnzEntries(); c++) {
+        if ((IsInAlbum(c) != 0) && at(c).BisDate >= Sim.Date) {
+            if (at(c).InPlan == 0 && at(c).BisDate == Sim.Date) {
+                Anz++;
+            }
+        }
+    }
+
+    return (Anz);
+}
+
+//--------------------------------------------------------------------------------------------
+// Returns the number of open Order flights which still need to be done:
+//--------------------------------------------------------------------------------------------
+SLONG CAuftraege::GetNumOpen() {
+    SLONG c = 0;
+    SLONG Anz = 0;
+
+    for (c = 0; c < AnzEntries(); c++) {
+        if ((IsInAlbum(c) != 0) && at(c).BisDate >= Sim.Date) {
+            if (at(c).InPlan == 0) {
+                Anz++;
+            }
+        }
+    }
+
+    return (Anz);
+}
diff --git a/BotHelper.cpp b/BotHelper.cpp
new file mode 100644
index 0000000..e1436a8
--- /dev/null
+++ b/BotHelper.cpp
@@ -0,0 +1,420 @@
+#include "BotHelper.h"
+
+#include "BotPlaner.h"
+#include "compat_global.h"
+#include "compat_misc.h"
+
+#include <iostream>
+
+// Öffnungszeiten:
+extern SLONG timeDutyOpen;
+extern SLONG timeDutyClose;
+extern SLONG timeArabOpen;
+extern SLONG timeLastClose;
+extern SLONG timeMuseOpen;
+extern SLONG timeReisClose;
+extern SLONG timeMaklClose;
+extern SLONG timeWerbOpen;
+
+// #define PRINT_OVERALL 1
+
+static void setColorForFlightJob(SLONG objectType) {
+    std::cout << "\e[1;";
+    if (objectType == 1) {
+        std::cout << "34";
+    } else if (objectType == 2) {
+        std::cout << "32";
+    } else if (objectType == 4) {
+        std::cout << "33";
+    } else {
+        std::cout << "35";
+    }
+    std::cout << "m";
+}
+
+static void resetColor() { std::cout << "\e[m"; }
+
+namespace Helper {
+
+CString getWeekday(UWORD date) { return StandardTexte.GetS(TOKEN_SCHED, 3010 + (date + Sim.StartWeekday) % 7); }
+
+void printJob(const CAuftrag &qAuftrag) {
+    CString strDate = (qAuftrag.Date == qAuftrag.BisDate) ? getWeekday(qAuftrag.Date) : getWeekday(qAuftrag.BisDate);
+    CString strDist(Einheiten[EINH_KM].bString(Cities.CalcDistance(qAuftrag.VonCity, qAuftrag.NachCity) / 1000));
+    CString strPraemie(Insert1000erDots(qAuftrag.Strafe));
+    CString strStrafe(Insert1000erDots(qAuftrag.Praemie));
+    hprintf("%s -> %s (%u) (%s, %s, P: %s $, S: %s $)", (LPCTSTR)Cities[qAuftrag.VonCity].Kuerzel, (LPCTSTR)Cities[qAuftrag.NachCity].Kuerzel,
+            qAuftrag.Personen, (LPCTSTR)strDist, (LPCTSTR)strDate, (LPCTSTR)strPraemie, (LPCTSTR)strStrafe);
+}
+
+void printRoute(const CRoute &qRoute) {
+    CString strDist(Einheiten[EINH_KM].bString(Cities.CalcDistance(qRoute.VonCity, qRoute.NachCity) / 1000));
+    hprintf("%s -> %s (Bedarf: %ld, Faktor: %f, %s)", (LPCTSTR)Cities[qRoute.VonCity].Kuerzel, (LPCTSTR)Cities[qRoute.NachCity].Kuerzel, qRoute.Bedarf,
+            qRoute.Faktor, (LPCTSTR)strDist);
+}
+
+void printFreight(const CFracht &qAuftrag) {
+    CString strDate = (qAuftrag.Date == qAuftrag.BisDate) ? getWeekday(qAuftrag.Date) : getWeekday(qAuftrag.BisDate);
+    CString strDist(Einheiten[EINH_KM].bString(Cities.CalcDistance(qAuftrag.VonCity, qAuftrag.NachCity) / 1000));
+    CString strPraemie(Insert1000erDots(qAuftrag.Strafe));
+    CString strStrafe(Insert1000erDots(qAuftrag.Praemie));
+    hprintf("%s -> %s (%ld tons total, %ld left, %ld open) (%s, %s, P: %s $, S: %s $)", (LPCTSTR)Cities[qAuftrag.VonCity].Kuerzel,
+            (LPCTSTR)Cities[qAuftrag.NachCity].Kuerzel, qAuftrag.Tons, qAuftrag.TonsLeft, qAuftrag.TonsOpen, (LPCTSTR)strDist, (LPCTSTR)strDate,
+            (LPCTSTR)strPraemie, (LPCTSTR)strStrafe);
+}
+
+std::string getRouteName(const CRoute &qRoute) {
+    return {bprintf("%s -> %s", (LPCTSTR)Cities[qRoute.VonCity].Kuerzel, (LPCTSTR)Cities[qRoute.NachCity].Kuerzel)};
+}
+
+std::string getJobName(const CAuftrag &qAuftrag) {
+    return {bprintf("%s -> %s", (LPCTSTR)Cities[qAuftrag.VonCity].Kuerzel, (LPCTSTR)Cities[qAuftrag.NachCity].Kuerzel)};
+}
+
+std::string getFreightName(const CFracht &qAuftrag) {
+    return {bprintf("%s -> %s", (LPCTSTR)Cities[qAuftrag.VonCity].Kuerzel, (LPCTSTR)Cities[qAuftrag.NachCity].Kuerzel)};
+}
+
+void printFPE(const CFlugplanEintrag &qFPE) {
+    CString strInfo = bprintf("%s -> %s (%s %ld -> %s %ld)", (LPCTSTR)Cities[qFPE.VonCity].Kuerzel, (LPCTSTR)Cities[qFPE.NachCity].Kuerzel,
+                              (LPCTSTR)getWeekday(qFPE.Startdate), qFPE.Startzeit, (LPCTSTR)getWeekday(qFPE.Landedate), qFPE.Landezeit);
+
+    CString strType = "Auto   ";
+    if (qFPE.ObjectType == 1) {
+        strType = "Route  ";
+    } else if (qFPE.ObjectType == 2) {
+        strType = "Auftrag";
+    } else if (qFPE.ObjectType == 4) {
+        strType = "Fracht ";
+    }
+    CString strDist(Einheiten[EINH_KM].bString(Cities.CalcDistance(qFPE.VonCity, qFPE.NachCity) / 1000));
+    hprintf("%s: %s (%u, %s)", (LPCTSTR)strType, (LPCTSTR)strInfo, qFPE.Passagiere, (LPCTSTR)strDist);
+}
+
+const CFlugplanEintrag *getLastFlight(const CPlane &qPlane) {
+    const auto &qFlightPlan = qPlane.Flugplan.Flug;
+    for (int c = qFlightPlan.AnzEntries() - 1; c >= 0; c--) {
+        auto *qFPE = &qFlightPlan[c];
+        if (qFPE->ObjectType <= 0) {
+            continue;
+        }
+        return qFPE;
+    }
+    return nullptr;
+}
+
+const CFlugplanEintrag *getLastFlightNotAfter(const CPlane &qPlane, PlaneTime ignoreFrom) {
+    const auto &qFlightPlan = qPlane.Flugplan.Flug;
+    for (int c = qFlightPlan.AnzEntries() - 1; c >= 0; c--) {
+        auto *qFPE = &qFlightPlan[c];
+        if (qFPE->ObjectType <= 0) {
+            continue;
+        }
+        if (PlaneTime{qFPE->Startdate, qFPE->Startzeit} >= ignoreFrom) {
+            continue;
+        }
+        return qFPE;
+    }
+    return nullptr;
+}
+
+std::pair<PlaneTime, int> getPlaneAvailableTimeLoc(const CPlane &qPlane, std::optional<PlaneTime> ignoreFrom) {
+    std::pair<PlaneTime, int> res{};
+    res.second = qPlane.Flugplan.StartCity;
+
+    const CFlugplanEintrag *qFPE = ignoreFrom.has_value() ? getLastFlightNotAfter(qPlane, ignoreFrom.value()) : getLastFlight(qPlane);
+    if (qFPE != nullptr) {
+        res.first = {qFPE->Landedate, qFPE->Landezeit + kDurationExtra};
+        res.second = qFPE->NachCity;
+    }
+    PlaneTime currentTime{Sim.Date, Sim.GetHour() + kAvailTimeExtra};
+    if (currentTime > res.first) {
+        res.first = currentTime;
+    }
+    return res;
+}
+
+SLONG checkPlaneSchedule(const PLAYER &qPlayer, SLONG planeId, bool printOnErrorOnly) {
+    if (qPlayer.Planes.IsInAlbum(planeId) == 0) {
+        return 0;
+    }
+    auto &qPlane = qPlayer.Planes[planeId];
+    return checkPlaneSchedule(qPlayer, qPlane, printOnErrorOnly);
+}
+
+SLONG checkPlaneSchedule(const PLAYER &qPlayer, const CPlane &qPlane, bool printOnErrorOnly) {
+    SLONG nIncorrect = 0;
+    auto nIncorredOld = nIncorrect;
+
+    auto &qFluege = qPlane.Flugplan.Flug;
+    for (SLONG d = 0; d < qFluege.AnzEntries(); d++) {
+        if (qFluege[d].ObjectType == 0) {
+            continue;
+        }
+
+        /* check duration */
+        PlaneTime time{qFluege[d].Startdate, qFluege[d].Startzeit};
+        time += Cities.CalcFlugdauer(qFluege[d].VonCity, qFluege[d].NachCity, qPlane.ptGeschwindigkeit);
+        if ((qFluege[d].Landedate != time.getDate()) || (qFluege[d].Landezeit != time.getHour())) {
+            redprintf("Bot::checkPlaneSchedule(): CFlugplanEintrag has invalid landing time: %s %ld, should be %s %ld",
+                      (LPCTSTR)getWeekday(qFluege[d].Landedate), qFluege[d].Landezeit, (LPCTSTR)getWeekday(time.getDate()), time.getHour());
+            printFPE(qFluege[d]);
+        }
+
+        /* check overlap */
+        if (d > 0) {
+            if (qFluege[d].Startdate < qFluege[d - 1].Landedate ||
+                (qFluege[d].Startdate == qFluege[d - 1].Landedate && qFluege[d].Startzeit < qFluege[d - 1].Landezeit)) {
+                nIncorrect++;
+                redprintf("Bot::checkPlaneSchedule(): Job (%s -> %s) on plane %s overlaps with previous job (%s -> %s)",
+                          (LPCTSTR)Cities[qFluege[d].VonCity].Kuerzel, (LPCTSTR)Cities[qFluege[d].NachCity].Kuerzel, (LPCTSTR)qPlane.Name,
+                          (LPCTSTR)Cities[qFluege[d - 1].VonCity].Kuerzel, (LPCTSTR)Cities[qFluege[d - 1].NachCity].Kuerzel);
+            }
+            if (qFluege[d].VonCity != qFluege[d - 1].NachCity) {
+                nIncorrect++;
+                redprintf(
+                    "Bot::checkPlaneSchedule(): Start location of job (%s -> %s) on plane %s does not matching landing location of previous job (%s -> %s)",
+                    (LPCTSTR)Cities[qFluege[d].VonCity].Kuerzel, (LPCTSTR)Cities[qFluege[d].NachCity].Kuerzel, (LPCTSTR)qPlane.Name,
+                    (LPCTSTR)Cities[qFluege[d - 1].VonCity].Kuerzel, (LPCTSTR)Cities[qFluege[d - 1].NachCity].Kuerzel);
+            }
+        }
+
+        /* check route jobs */
+        if (qFluege[d].ObjectType == 1) {
+            auto &qAuftrag = Routen[qFluege[d].ObjectId];
+
+            if (qFluege[d].VonCity != qAuftrag.VonCity || qFluege[d].NachCity != qAuftrag.NachCity) {
+                nIncorrect++;
+                redprintf("Bot::checkPlaneSchedule(): CFlugplanEintrag does not match CRoute for job (%s)", getRouteName(qAuftrag).c_str());
+                printRoute(qAuftrag);
+                printFPE(qFluege[d]);
+            }
+
+            if (qFluege[d].Okay != 0) {
+                nIncorrect++;
+                redprintf("Bot::checkPlaneSchedule(): Route (%s) for plane %s is not scheduled correctly", getRouteName(qAuftrag).c_str(),
+                          (LPCTSTR)qPlane.Name);
+            }
+
+            if (qPlane.ptReichweite * 1000 < Cities.CalcDistance(qAuftrag.VonCity, qAuftrag.NachCity)) {
+                nIncorrect++;
+                redprintf("Bot::checkPlaneSchedule(): Route (%s) exceeds range for plane %s", getRouteName(qAuftrag).c_str(), (LPCTSTR)qPlane.Name);
+            }
+        }
+
+        /* check flight jobs */
+        if (qFluege[d].ObjectType == 2) {
+            auto &qAuftrag = qPlayer.Auftraege[qFluege[d].ObjectId];
+
+            if (qFluege[d].VonCity != qAuftrag.VonCity || qFluege[d].NachCity != qAuftrag.NachCity) {
+                nIncorrect++;
+                redprintf("Bot::checkPlaneSchedule(): CFlugplanEintrag start/destination does not match CAuftrag for job (%s)", getJobName(qAuftrag).c_str());
+                printJob(qAuftrag);
+                printFPE(qFluege[d]);
+            }
+
+            if ((qFluege[d].Passagiere + qFluege[d].PassagiereFC) != qAuftrag.Personen) {
+                nIncorrect++;
+                redprintf("Bot::checkPlaneSchedule(): CFlugplanEintrag passenger count does not match CAuftrag for job (%s)", getJobName(qAuftrag).c_str());
+                printJob(qAuftrag);
+                printFPE(qFluege[d]);
+            }
+
+            if (qFluege[d].Okay != 0) {
+                nIncorrect++;
+                redprintf("Bot::checkPlaneSchedule(): Job (%s) for plane %s is not scheduled correctly", getJobName(qAuftrag).c_str(), (LPCTSTR)qPlane.Name);
+            }
+
+            if (qPlane.ptReichweite * 1000 < Cities.CalcDistance(qAuftrag.VonCity, qAuftrag.NachCity)) {
+                nIncorrect++;
+                redprintf("Bot::checkPlaneSchedule(): Job (%s) exceeds range for plane %s", getJobName(qAuftrag).c_str(), (LPCTSTR)qPlane.Name);
+            }
+
+            if (qFluege[d].Startdate < qAuftrag.Date) {
+                nIncorrect++;
+                redprintf("Bot::checkPlaneSchedule(): Job (%s) starts too early (%s instead of %s) for plane %s", getJobName(qAuftrag).c_str(),
+                          (LPCTSTR)getWeekday(qFluege[d].Startdate), (LPCTSTR)getWeekday(qAuftrag.Date), (LPCTSTR)qPlane.Name);
+            }
+
+            if (qFluege[d].Startdate > qAuftrag.BisDate) {
+                nIncorrect++;
+                redprintf("Bot::checkPlaneSchedule(): Job (%s) starts too late (%s instead of %s) for plane %s", getJobName(qAuftrag).c_str(),
+                          (LPCTSTR)getWeekday(qFluege[d].Startdate), (LPCTSTR)getWeekday(qAuftrag.BisDate), (LPCTSTR)qPlane.Name);
+            }
+
+            if (qPlane.ptPassagiere < SLONG(qAuftrag.Personen)) {
+                nIncorrect++;
+                redprintf("Bot::checkPlaneSchedule(): Job (%s) exceeds number of seats for plane %s", getJobName(qAuftrag).c_str(), (LPCTSTR)qPlane.Name);
+            }
+        }
+
+        /* check freight jobs */
+        if (qFluege[d].ObjectType == 4) {
+            auto &qAuftrag = qPlayer.Frachten[qFluege[d].ObjectId];
+
+            if (qFluege[d].VonCity != qAuftrag.VonCity || qFluege[d].NachCity != qAuftrag.NachCity) {
+                nIncorrect++;
+                redprintf("Bot::checkPlaneSchedule(): CFlugplanEintrag does not match CFracht for job (%s)", getFreightName(qAuftrag).c_str());
+                printFreight(qAuftrag);
+                printFPE(qFluege[d]);
+            }
+
+            if (qFluege[d].Okay != 0) {
+                nIncorrect++;
+                redprintf("Bot::checkPlaneSchedule(): Freight job (%s) for plane %s is not scheduled correctly", getFreightName(qAuftrag).c_str(),
+                          (LPCTSTR)qPlane.Name);
+            }
+
+            if (qPlane.ptReichweite * 1000 < Cities.CalcDistance(qAuftrag.VonCity, qAuftrag.NachCity)) {
+                nIncorrect++;
+                redprintf("Bot::checkPlaneSchedule(): Freight job (%s) exceeds range for plane %s", getFreightName(qAuftrag).c_str(), (LPCTSTR)qPlane.Name);
+            }
+
+            if (qFluege[d].Startdate < qAuftrag.Date) {
+                nIncorrect++;
+                redprintf("Bot::checkPlaneSchedule(): Freight job (%s) starts too early (%s instead of %s) for plane %s", getFreightName(qAuftrag).c_str(),
+                          (LPCTSTR)getWeekday(qFluege[d].Startdate), (LPCTSTR)getWeekday(qAuftrag.Date), (LPCTSTR)qPlane.Name);
+            }
+
+            if (qFluege[d].Startdate > qAuftrag.BisDate) {
+                nIncorrect++;
+                redprintf("Bot::checkPlaneSchedule(): Freight job (%s) starts too late (%s instead of %s) for plane %s", getFreightName(qAuftrag).c_str(),
+                          (LPCTSTR)getWeekday(qFluege[d].Startdate), (LPCTSTR)getWeekday(qAuftrag.BisDate), (LPCTSTR)qPlane.Name);
+            }
+        }
+    }
+    if ((nIncorrect > nIncorredOld) || !printOnErrorOnly) {
+        printFlightJobs(qPlayer, qPlane);
+    }
+    return nIncorrect;
+}
+
+SLONG checkFlightJobs(const PLAYER &qPlayer) {
+    SLONG nIncorrect = 0;
+    SLONG nPlanes = 0;
+    for (SLONG c = 0; c < qPlayer.Planes.AnzEntries(); c++) {
+        if (qPlayer.Planes.IsInAlbum(c) == 0) {
+            continue;
+        }
+        nIncorrect += checkPlaneSchedule(qPlayer, c, false);
+        nPlanes++;
+    }
+    hprintf("Bot::checkFlightJobs(): Found %ld problems for %ld planes.", nIncorrect, nPlanes);
+    return nIncorrect;
+}
+
+void printFlightJobs(const PLAYER &qPlayer, SLONG planeId) {
+    if (qPlayer.Planes.IsInAlbum(planeId) == 0) {
+        return;
+    }
+    auto &qPlane = qPlayer.Planes[planeId];
+    printFlightJobs(qPlayer, qPlane);
+}
+
+void printFlightJobs(const PLAYER &qPlayer, const CPlane &qPlane) {
+    auto &qFluege = qPlane.Flugplan.Flug;
+
+    hprintf("Bot::printFlightJobs(): Schedule for plane %s:", (LPCTSTR)qPlane.Name);
+
+    /* print job list */
+    for (SLONG d = 0; d < qFluege.AnzEntries(); d++) {
+        auto objectType = qFluege[d].ObjectType;
+        if (objectType == 0) {
+            continue;
+        }
+        setColorForFlightJob(objectType);
+        printf("%c> ", 'A' + (d % 26));
+        printFPE(qFluege[d]);
+        if (objectType == 1) {
+            printf("%c>          ", 'A' + (d % 26));
+            printRoute(Routen[qFluege[d].ObjectId]);
+        } else if (objectType == 2) {
+            printf("%c>          ", 'A' + (d % 26));
+            printJob(qPlayer.Auftraege[qFluege[d].ObjectId]);
+        } else if (objectType == 4) {
+            printf("%c>          ", 'A' + (d % 26));
+            printFreight(qPlayer.Frachten[qFluege[d].ObjectId]);
+        }
+        resetColor();
+    }
+
+    /* render schedule to ASCII */
+    SLONG idx = 0;
+    for (SLONG day = Sim.Date; day < Sim.Date + 7; day++) {
+        for (SLONG i = 0; i < 24; i++) {
+            while ((idx < qFluege.AnzEntries()) &&
+                   (qFluege[idx].ObjectType == 0 || qFluege[idx].Landedate < day || (qFluege[idx].Landedate == day && qFluege[idx].Landezeit < i))) {
+                idx++;
+            }
+
+            if (idx == qFluege.AnzEntries()) {
+                std::cout << ".";
+                continue;
+            }
+
+            auto id = qFluege[idx].ObjectId;
+            if (id < 0) {
+                continue;
+            }
+
+            if (qFluege[idx].Startdate < day || (qFluege[idx].Startdate == day && qFluege[idx].Startzeit <= i)) {
+                setColorForFlightJob(qFluege[idx].ObjectType);
+                std::cout << static_cast<char>('A' + (idx % 26));
+                resetColor();
+            } else {
+                std::cout << ".";
+            }
+        }
+        std::cout << std::endl;
+    }
+}
+
+SLONG calculateScheduleGain(const PLAYER &qPlayer, SLONG planeId) {
+    if (qPlayer.Planes.IsInAlbum(planeId) == 0) {
+        return 0;
+    }
+
+    SLONG gain = 0;
+    auto &qPlane = qPlayer.Planes[planeId];
+    auto &qFlightPlan = qPlane.Flugplan.Flug;
+    for (SLONG c = qFlightPlan.AnzEntries() - 1; c >= 0; c--) {
+        if (qFlightPlan[c].ObjectType <= 0) {
+            continue;
+        }
+        gain += qFlightPlan[c].GetEinnahmen(qPlayer.PlayerNum, qPlane);
+        gain -= CalculateFlightCostNoTank(qFlightPlan[c].VonCity, qFlightPlan[c].NachCity, qPlane.ptVerbrauch, qPlane.ptGeschwindigkeit);
+    }
+    return gain;
+}
+
+bool checkRoomOpen(SLONG roomId) {
+    SLONG time = Sim.Time;
+    switch (roomId) {
+    case ACTION_VISITDUTYFREE:
+        return (time >= timeDutyOpen && ((Sim.Weekday != 5 && Sim.Weekday != 6) || time <= timeDutyClose - 60000));
+    case ACTION_BUY_KEROSIN:
+        [[fallthrough]];
+    case ACTION_BUY_KEROSIN_TANKS:
+        return (time >= timeArabOpen && Sim.Weekday != 6);
+    case ACTION_CHECKAGENT1:
+        return (time <= timeLastClose - 60000 && Sim.Weekday != 5);
+    case ACTION_BUYUSEDPLANE:
+        return (time >= timeMuseOpen && Sim.Weekday != 5 && Sim.Weekday != 6);
+    case ACTION_CHECKAGENT2:
+        return (time <= timeReisClose - 60000);
+    case ACTION_BUYNEWPLANE:
+        return (time <= timeMaklClose - 60000);
+    case ACTION_WERBUNG:
+        [[fallthrough]];
+    case ACTION_WERBUNG_ROUTES:
+        return (Sim.Difficulty >= DIFF_NORMAL || Sim.Difficulty == DIFF_FREEGAME) && (time >= timeWerbOpen && Sim.Weekday != 5 && Sim.Weekday != 6);
+    case ACTION_VISITSECURITY:
+        [[fallthrough]];
+    case ACTION_VISITSECURITY2:
+        return (Sim.nSecOutDays <= 0);
+    default:
+        return true;
+    }
+    return true;
+}
+} // namespace Helper
diff --git a/BotHelper.h b/BotHelper.h
new file mode 100644
index 0000000..e2fa6a2
--- /dev/null
+++ b/BotHelper.h
@@ -0,0 +1,34 @@
+#include <optional>
+
+#include "compat.h"
+
+class PlaneTime;
+
+namespace Helper {
+
+CString getWeekday(UWORD date);
+
+void printJob(const CAuftrag &qAuftrag);
+void printRoute(const CRoute &qRoute);
+void printFreight(const CFracht &qAuftrag);
+
+std::string getRouteName(const CRoute &qRoute);
+std::string getJobName(const CAuftrag &qAuftrag);
+std::string getFreightName(const CFracht &qAuftrag);
+
+void printFPE(const CFlugplanEintrag &qFPE);
+
+const CFlugplanEintrag *getLastFlight(const CPlane &qPlane);
+const CFlugplanEintrag *getLastFlightNotAfter(const CPlane &qPlane, PlaneTime ignoreFrom);
+std::pair<PlaneTime, int> getPlaneAvailableTimeLoc(const CPlane &qPlane, std::optional<PlaneTime> ignoreFrom);
+
+SLONG checkPlaneSchedule(const PLAYER &qPlayer, SLONG planeId, bool printOnErrorOnly);
+SLONG checkPlaneSchedule(const PLAYER &qPlayer, const CPlane &qPlane, bool printOnErrorOnly);
+SLONG checkFlightJobs(const PLAYER &qPlayer);
+void printFlightJobs(const PLAYER &qPlayer, SLONG planeId);
+void printFlightJobs(const PLAYER &qPlayer, const CPlane &qPlane);
+SLONG calculateScheduleGain(const PLAYER &qPlayer, SLONG planeId);
+
+bool checkRoomOpen(SLONG roomId);
+
+} // namespace Helper
\ No newline at end of file
diff --git a/BotPlaner.cpp b/BotPlaner.cpp
new file mode 100644
index 0000000..bcefaed
--- /dev/null
+++ b/BotPlaner.cpp
@@ -0,0 +1,516 @@
+#include "BotPlaner.h"
+
+#include "BotHelper.h"
+#include "compat_global.h"
+#include "compat_misc.h"
+#include "GameMechanic.h"
+
+#include <algorithm>
+#include <iostream>
+#include <unordered_map>
+
+// #define PRINT_DETAIL 1
+// #define PRINT_OVERALL 1
+
+const int kAvailTimeExtra = 2;
+const int kDurationExtra = 1;
+const int kScheduleForNextDays = 4;
+static const bool kCanDropJobs = false;
+
+static SLONG getPremiumEmptyFlight(const CPlane *qPlane, SLONG VonCity, SLONG NachCity) {
+    return (qPlane->ptPassagiere * Cities.CalcDistance(VonCity, NachCity) / 1000 / 40);
+}
+
+BotPlaner::BotPlaner(PLAYER &player, const CPlanes &planes, JobOwner jobOwner, std::vector<int> intJobSource)
+    : qPlayer(player), mJobOwner(jobOwner), mIntJobSource(std::move(intJobSource)), qPlanes(planes) {
+    if (jobOwner == JobOwner::International) {
+        for (const auto &i : mIntJobSource) {
+            if (i < 0 || i >= AuslandsAuftraege.size()) {
+                redprintf("BotPlaner::BotPlaner(): Invalid intJobSource given: %d", i);
+                mJobOwner = JobOwner::Backlog;
+            }
+        }
+        if (mIntJobSource.empty()) {
+            redprintf("BotPlaner::BotPlaner(): No intJobSource given.");
+            mJobOwner = JobOwner::Backlog;
+        }
+    } else if (jobOwner == JobOwner::InternationalFreight) {
+        for (const auto &i : mIntJobSource) {
+            if (i < 0 || i >= AuslandsFrachten.size()) {
+                redprintf("BotPlaner::BotPlaner(): Invalid intJobSource given.");
+                mJobOwner = JobOwner::BacklogFreight;
+            }
+        }
+        if (mIntJobSource.empty()) {
+            redprintf("BotPlaner::BotPlaner(): No intJobSource given.");
+            mJobOwner = JobOwner::BacklogFreight;
+        }
+    } else {
+        if (!mIntJobSource.empty()) {
+            redprintf("BotPlaner::BotPlaner(): intJobSource does not need to be given for this job source.");
+        }
+    }
+}
+
+void BotPlaner::printSolution(const Solution &solution, const std::vector<FlightJob> &list) {
+    std::cout << "Solution has premium = " << solution.totalPremium << std::endl;
+    for (const auto &i : solution.jobs) {
+        std::cout << i.start.getDate() << ":" << i.start.getHour() << "  ";
+        const auto &job = list[i.jobIdx];
+        Helper::printJob(job.auftrag);
+    }
+    std::cout << std::endl;
+}
+
+void BotPlaner::printGraph(const std::vector<PlaneState> &planeStates, const std::vector<FlightJob> &list, const Graph &g) {
+    std::cout << "digraph G {" << std::endl;
+    for (int i = 0; i < g.nNodes; i++) {
+        auto &curInfo = g.nodeInfo[i];
+
+        std::cout << "node" << i << " [";
+        if (i >= g.nPlanes) {
+            auto &job = list[i - g.nPlanes].auftrag;
+            std::cout << "label=\"" << (LPCTSTR)Cities[job.VonCity].Kuerzel << " => " << (LPCTSTR)Cities[job.NachCity].Kuerzel << "\\n";
+            // std::cout << "(" << job.Personen  << ", " << CalcDistance(job.VonCity, job.NachCity);
+            // std::cout << ", P: " << job.Praemie << " $, F: " << job.Strafe << " $)\\n";
+            std::cout << "earning " << curInfo.premium << " $, " << curInfo.duration << " hours\\n";
+            std::cout << "earliest: " << Helper::getWeekday(curInfo.earliest) << ", latest " << Helper::getWeekday(curInfo.latest) << "\\n";
+            std::cout << "\"";
+        } else {
+            const auto &planeState = planeStates[i];
+            const auto &qPlane = qPlanes[planeState.planeId];
+            std::cout << "label=\"start for " << qPlane.Name << "\",shape=Mdiamond";
+        }
+        std::cout << "];" << std::endl;
+    }
+    for (int i = 0; i < g.nNodes; i++) {
+        auto &curInfo = g.nodeInfo[i];
+        for (int j = 0; j < g.nNodes; j++) {
+            if (g.adjMatrix[i][j].cost < 0) {
+                continue;
+            }
+            std::cout << "node" << i << " -> "
+                      << "node" << j << " [";
+            std::cout << "label=\"" << g.adjMatrix[i][j].cost << " $, " << g.adjMatrix[i][j].duration << " h\"";
+            for (int n = 0; n < 3 && n < curInfo.bestNeighbors.size(); n++) {
+                if (curInfo.bestNeighbors[n] == j) {
+                    std::cout << ", penwidth=" << (8 - 2 * n);
+                    break;
+                }
+            }
+            std::cout << "];" << std::endl;
+        }
+    }
+    std::cout << "}" << std::endl;
+}
+
+void BotPlaner::collectAllFlightJobs(const std::vector<int> &planeIds) {
+    mJobList.clear();
+    std::vector<JobSource> sources;
+    if (mJobOwner == JobOwner::TravelAgency) {
+        sources.emplace_back(&ReisebueroAuftraege, mJobOwner);
+    } else if (mJobOwner == JobOwner::LastMinute) {
+        sources.emplace_back(&LastMinuteAuftraege, mJobOwner);
+    } else if (mJobOwner == JobOwner::Freight) {
+        sources.emplace_back(&gFrachten, mJobOwner);
+    } else if (mJobOwner == JobOwner::International) {
+        for (const auto &i : mIntJobSource) {
+            sources.emplace_back(&AuslandsAuftraege[i], mJobOwner);
+            sources.back().sourceId = i;
+        }
+    } else if (mJobOwner == JobOwner::InternationalFreight) {
+        for (const auto &i : mIntJobSource) {
+            sources.emplace_back(&AuslandsFrachten[i], mJobOwner);
+            sources.back().sourceId = i;
+        }
+    }
+
+    /* jobs already in planer */
+    sources.emplace_back(&qPlayer.Auftraege, JobOwner::Backlog);
+
+    /* freight jobs already in planer */
+    sources.emplace_back(&qPlayer.Frachten, JobOwner::BacklogFreight);
+
+    /* create list of open jobs */
+    for (const auto &source : sources) {
+        for (int i = 0; source.jobs && i < source.jobs->AnzEntries(); i++) {
+            if (source.jobs->IsInAlbum(i) == 0) {
+                continue;
+            }
+            const auto &job = source.jobs->at(i);
+            if (job.InPlan != 0 || job.Praemie < 0) {
+                continue;
+            }
+            if (job.Date < Sim.Date + kScheduleForNextDays) {
+                mJobList.emplace_back(source.jobs->GetIdFromIndex(i), source.sourceId, job, source.owner);
+            }
+        }
+        /* job source B: Freight */
+        for (int i = 0; source.freight && i < source.freight->AnzEntries(); i++) {
+            if (source.freight->IsInAlbum(i) == 0) {
+                continue;
+            }
+            const auto &job = source.freight->at(i);
+            if (job.InPlan != 0 || job.Praemie < 0) {
+                continue;
+            }
+            if (job.Date < Sim.Date + kScheduleForNextDays) {
+                // jobList.emplace_back(source.jobs->GetIdFromIndex(i), source.sourceId, job, source.owner);
+            }
+        }
+    }
+
+    /* add jobs that will be re-planned */
+    for (auto i : planeIds) {
+        const auto &qFlightPlan = qPlanes[i].Flugplan.Flug;
+        for (int c = qFlightPlan.AnzEntries() - 1; c >= 0; c--) {
+            const auto &qFPE = qFlightPlan[c];
+            if (PlaneTime{qFPE.Startdate, qFPE.Startzeit} < mScheduleFromTime) {
+                continue;
+            }
+            if (qFPE.ObjectType == 2) {
+                mJobList.emplace_back(qFPE.ObjectId, -1, qPlayer.Auftraege[qFPE.ObjectId], JobOwner::Planned);
+            }
+            // TODO: JobOwner::PlannedFreight
+        }
+    }
+
+    /* sort list of jobs */
+    std::sort(mJobList.begin(), mJobList.end(), [](const FlightJob &a, const FlightJob &b) {
+        if (kCanDropJobs) {
+            return (a.auftrag.Praemie + (a.wasTaken() ? a.auftrag.Strafe : 0)) > (b.auftrag.Praemie + (b.wasTaken() ? b.auftrag.Strafe : 0));
+        }
+        if (a.wasTaken() != b.wasTaken()) {
+            return a.wasTaken();
+        }
+        return a.auftrag.Praemie > b.auftrag.Praemie;
+    });
+
+    for (int i = 0; i < mJobList.size(); i++) {
+        if (mJobList[i].owner == JobOwner::Planned || mJobList[i].owner == JobOwner::PlannedFreight) {
+            mExistingJobsById[mJobList[i].id] = i;
+        }
+    }
+}
+
+void BotPlaner::findPlaneTypes() {
+    int nPlaneTypes = 0;
+    std::unordered_map<int, int> mapOldType2NewType;
+    for (auto &planeState : mPlaneStates) {
+        const auto &qPlane = qPlanes[planeState.planeId];
+        if (qPlane.TypeId == -1) {
+            planeState.planeTypeId = nPlaneTypes++;
+            mPlaneTypeToPlane.push_back(&qPlane);
+            continue;
+        }
+        if (mapOldType2NewType.end() == mapOldType2NewType.find(qPlane.TypeId)) {
+            mapOldType2NewType[qPlane.TypeId] = nPlaneTypes++;
+            mPlaneTypeToPlane.push_back(&qPlane);
+        }
+        planeState.planeTypeId = mapOldType2NewType[qPlane.TypeId];
+    }
+    assert(mPlaneTypeToPlane.size() == nPlaneTypes);
+
+#ifdef PRINT_OVERALL
+    std::cout << "There are " << mPlaneStates.size() << " planes of " << mPlaneTypeToPlane.size() << " types" << std::endl;
+#endif
+}
+
+std::vector<Graph> BotPlaner::prepareGraph() {
+    int nPlanes = mPlaneStates.size();
+    int nPlaneTypes = mPlaneTypeToPlane.size();
+
+    /* prepare graph */
+    std::vector<Graph> graphs(nPlaneTypes, Graph(nPlanes, mJobList.size()));
+    for (int pt = 0; pt < nPlaneTypes; pt++) {
+        auto &g = graphs[pt];
+
+        /* nodes */
+        for (int i = 0; i < g.nNodes; i++) {
+            auto &qNodeInfo = g.nodeInfo[i];
+
+            if (i >= nPlanes && (mJobList[i - nPlanes].bPlaneTypeEligible[pt] == 1)) {
+                auto &job = mJobList[i - nPlanes].auftrag;
+                const auto *plane = mPlaneTypeToPlane[pt];
+                qNodeInfo.jobIdx = i - nPlanes;
+                qNodeInfo.premium = job.Praemie - CalculateFlightCostNoTank(job.VonCity, job.NachCity, plane->ptVerbrauch, plane->ptGeschwindigkeit);
+                qNodeInfo.duration = kDurationExtra + Cities.CalcFlugdauer(job.VonCity, job.NachCity, plane->ptGeschwindigkeit);
+                qNodeInfo.earliest = job.Date;
+                qNodeInfo.latest = job.BisDate;
+            }
+        }
+
+        /* edges */
+        for (int i = 0; i < g.nNodes; i++) {
+            auto &qNodeInfo = g.nodeInfo[i];
+            std::vector<std::pair<int, int>> neighborList;
+            neighborList.reserve(g.nNodes);
+            for (int j = nPlanes; j < g.nNodes; j++) {
+                if (i == j) {
+                    continue; /* self edge not allowed */
+                }
+                if (g.nodeInfo[j].premium <= 0) {
+                    continue; /* job has no premium / not eligible for plane */
+                }
+                if (g.nodeInfo[i].earliest > g.nodeInfo[j].latest) {
+                    continue; /* not possible because date constraints */
+                }
+
+                int startCity = (i >= nPlanes) ? mJobList[i - nPlanes].auftrag.NachCity : mPlaneStates[i].currentCity;
+                int destCity = mJobList[j - nPlanes].auftrag.VonCity;
+                startCity = Cities.find(startCity);
+                destCity = Cities.find(destCity);
+                assert(startCity >= 0 && startCity < Cities.AnzEntries());
+                assert(destCity >= 0 && destCity < Cities.AnzEntries());
+                if (startCity != destCity) {
+                    const auto *plane = mPlaneTypeToPlane[pt];
+                    g.adjMatrix[i][j].cost = CalculateFlightCostNoTank(startCity, destCity, plane->ptVerbrauch, plane->ptGeschwindigkeit);
+                    g.adjMatrix[i][j].cost -= getPremiumEmptyFlight(plane, startCity, destCity);
+                    g.adjMatrix[i][j].duration = kDurationExtra + Cities.CalcFlugdauer(startCity, destCity, plane->ptGeschwindigkeit);
+                } else {
+                    g.adjMatrix[i][j].cost = 0;
+                    g.adjMatrix[i][j].duration = 0;
+                }
+                neighborList.emplace_back(j, g.nodeInfo[j].premium - g.adjMatrix[i][j].cost);
+            }
+
+            std::sort(neighborList.begin(), neighborList.end(), [](const std::pair<int, int> &a, const std::pair<int, int> &b) { return a.second > b.second; });
+            for (const auto &n : neighborList) {
+                qNodeInfo.bestNeighbors.push_back(n.first);
+            }
+        }
+#ifdef PRINT_OVERALL
+        printGraph(mPlaneStates, mJobList, graphs[pt]);
+#endif
+    }
+    return graphs;
+}
+
+bool BotPlaner::applySolutionForPlane(int planeId, const BotPlaner::Solution &solution) {
+    assert(planeId >= 0x1000000 && qPlanes.IsInAlbum(planeId));
+
+    for (auto &iter : solution.jobs) {
+        if (iter.jobIdx < 0 || iter.jobIdx >= mJobList.size()) {
+            redprintf("BotPlaner::applySolutionForPlane(): Skipping invalid job!");
+            continue;
+        }
+        auto &job = mJobList[iter.jobIdx];
+        const auto &startTime = iter.start;
+        const auto &endTime = iter.end;
+
+        /* take jobs that have not been taken yet */
+        if (!job.wasTaken()) {
+            int outAuftragsId = -1;
+            switch (job.owner) {
+            case JobOwner::TravelAgency:
+                GameMechanic::takeFlightJob(qPlayer, job.id, outAuftragsId);
+                break;
+            case JobOwner::LastMinute:
+                GameMechanic::takeLastMinuteJob(qPlayer, job.id, outAuftragsId);
+                break;
+            case JobOwner::Freight:
+                GameMechanic::takeFreightJob(qPlayer, job.id, outAuftragsId);
+                break;
+            case JobOwner::International:
+                assert(job.sourceId != -1);
+                GameMechanic::takeInternationalFlightJob(qPlayer, job.sourceId, job.id, outAuftragsId);
+                break;
+            case JobOwner::InternationalFreight:
+                assert(job.sourceId != -1);
+                GameMechanic::takeInternationalFreightJob(qPlayer, job.sourceId, job.id, outAuftragsId);
+                break;
+            default:
+                redprintf("BotPlaner::applySolutionForPlane(): Unknown job source: %ld", job.owner);
+                return false;
+            }
+
+            if (outAuftragsId < 0) {
+                redprintf("BotPlaner::applySolutionForPlane(): GameMechanic returned error when trying to take job!");
+                return false;
+            }
+            job.id = outAuftragsId;
+        }
+
+        /* plan taken jobs */
+#ifdef PRINT_OVERALL
+        hprintf("BotPlaner::applySolutionForPlane(): Plane %s: Scheduling job (%s) at %s %d, landing %s %d", (LPCTSTR)qPlanes[planeId].Name,
+                Helper::getJobName(job.auftrag).c_str(), (LPCTSTR)Helper::getWeekday(startTime.getDate()), startTime.getHour(),
+                (LPCTSTR)Helper::getWeekday(endTime.getDate()), endTime.getHour());
+#endif
+        if (job.isFreight()) {
+            if (!GameMechanic::planFreightJob(qPlayer, planeId, job.id, startTime.getDate(), startTime.getHour())) {
+                redprintf("BotPlaner::applySolutionForPlane(): GameMechanic::planFreightJob returned error!");
+                return false;
+            }
+        } else {
+            if (!GameMechanic::planFlightJob(qPlayer, planeId, job.id, startTime.getDate(), startTime.getHour())) {
+                redprintf("BotPlaner::applySolutionForPlane(): GameMechanic::planFlightJob returned error!");
+                return false;
+            }
+        }
+
+        /* check flight time */
+        bool found = false;
+        const auto &qFlightPlan = qPlanes[planeId].Flugplan.Flug;
+        for (SLONG d = 0; d < qFlightPlan.AnzEntries(); d++) {
+            const auto &flug = qFlightPlan[d];
+            if (flug.ObjectType != 2) {
+                continue;
+            }
+            if (flug.ObjectId != job.id) {
+                continue;
+            }
+
+            found = true;
+
+            if (PlaneTime(flug.Startdate, flug.Startzeit) != startTime) {
+                redprintf("BotPlaner::applySolutionForPlane(): Plane %s, schedule entry %ld: GameMechanic scheduled job (%s) at different start time (%s %d "
+                          "instead of "
+                          "%s %d)!",
+                          (LPCTSTR)qPlanes[planeId].Name, d, Helper::getJobName(job.auftrag).c_str(), (LPCTSTR)Helper::getWeekday(flug.Startdate),
+                          flug.Startzeit, (LPCTSTR)Helper::getWeekday(startTime.getDate()), startTime.getHour());
+            }
+            if ((PlaneTime(flug.Landedate, flug.Landezeit) + kDurationExtra) != endTime) {
+                redprintf(
+                    "BotPlaner::applySolutionForPlane(): Plane %s, schedule entry %ld: GameMechanic scheduled job (%s) with different landing time (%s %d "
+                    "instead of %s %d)!",
+                    (LPCTSTR)qPlanes[planeId].Name, d, Helper::getJobName(job.auftrag).c_str(), (LPCTSTR)Helper::getWeekday(flug.Landedate), flug.Landezeit,
+                    (LPCTSTR)Helper::getWeekday(endTime.getDate()), endTime.getHour());
+            }
+        }
+        if (!found) {
+            redprintf("BotPlaner::applySolutionForPlane(): Did not find job %s in flight plan!", Helper::getJobName(job.auftrag).c_str());
+        }
+    }
+    return true;
+}
+
+int BotPlaner::planFlights(const std::vector<int> &planeIdsInput, bool bUseImprovedAlgo) {
+    hprintf("BotPlaner::planFlights(): Current time: %d", Sim.GetHour());
+
+    mScheduleFromTime = {Sim.Date, Sim.GetHour() + kAvailTimeExtra};
+
+    /* find valid plane IDs */
+    std::vector<int> planeIds;
+    for (auto i : planeIdsInput) {
+        if (qPlanes.IsInAlbum(i) != 0) {
+            planeIds.push_back(i);
+        }
+    }
+
+    /* prepare list of jobs */
+    collectAllFlightJobs(planeIds);
+
+    /* statistics of existing jobs */
+    int nPreviouslyOwned = 0;
+    int nNewJobs = 0;
+    for (const auto &job : mJobList) {
+        if (job.wasTaken()) {
+            nPreviouslyOwned++;
+        } else {
+            nNewJobs++;
+        }
+    }
+
+    /* prepare list of planes */
+    mPlaneStates.clear();
+    mPlaneStates.reserve(planeIds.size());
+    for (auto i : planeIds) {
+        assert(i >= 0x1000000 && qPlanes.IsInAlbum(i));
+
+        mPlaneStates.push_back({});
+        auto &planeState = mPlaneStates.back();
+        planeState.planeId = i;
+        planeState.bJobIdAssigned.resize(mJobList.size());
+
+        /* determine when and where the plane will be available */
+        std::tie(planeState.currentTime, planeState.currentCity) = Helper::getPlaneAvailableTimeLoc(qPlanes[i], mScheduleFromTime);
+        planeState.currentCity = Cities.find(planeState.currentCity);
+        assert(planeState.currentCity >= 0 && planeState.currentCity < Cities.AnzEntries());
+        // #ifdef PRINT_OVERALL
+        Helper::checkPlaneSchedule(qPlayer, i, false);
+        hprintf("BotPlaner::planFlights(): After %s %ld: Plane %s is in %s @ %s %d", (LPCTSTR)Helper::getWeekday(mScheduleFromTime.getDate()),
+                mScheduleFromTime.getHour(), (LPCTSTR)qPlanes[i].Name, (LPCTSTR)Cities[planeState.currentCity].Kuerzel,
+                (LPCTSTR)Helper::getWeekday(planeState.currentTime.getDate()), planeState.currentTime.getHour());
+        // #endif
+    }
+
+    /* find number of unique plane types */
+    findPlaneTypes();
+    int nPlaneTypes = mPlaneTypeToPlane.size();
+    for (auto &job : mJobList) {
+        job.bPlaneTypeEligible.resize(nPlaneTypes);
+    }
+
+    /* figure out which jobs are eligible for which plane */
+    for (auto &planeState : mPlaneStates) {
+        const auto &qPlane = qPlanes[planeState.planeId];
+
+        /* filter jobs that exceed range / seats */
+        int eligibleJobs = 0;
+        for (auto &job : mJobList) {
+            if (job.auftrag.Personen <= qPlane.ptPassagiere && job.auftrag.FitsInPlane(qPlane)) {
+                job.bPlaneTypeEligible[planeState.planeTypeId] = 1;
+                eligibleJobs++;
+            }
+        }
+#ifdef PRINT_OVERALL
+        std::cout << "Plane " << qPlane.Name << " is able to fly " << eligibleJobs << " / " << mJobList.size() << " jobs" << std::endl;
+#endif
+    }
+
+    /* prepare graph */
+    std::vector<Graph> graphs = prepareGraph();
+
+    /* start algo */
+    int nJobsScheduled{0};
+    int totalGain{0};
+    if (bUseImprovedAlgo) {
+        std::tie(nJobsScheduled, totalGain) = algo2(graphs);
+    } else {
+        std::tie(nJobsScheduled, totalGain) = algo1(graphs);
+    }
+
+    /* check statistics */
+    int nPreviouslyOwnedScheduled = 0;
+    int nNewJobsScheduled = 0;
+    for (const auto &job : mJobList) {
+        if (job.assignedtoPlaneId < 0) {
+            continue;
+        }
+        if (job.wasTaken()) {
+            nPreviouslyOwnedScheduled++;
+        } else {
+            nNewJobsScheduled++;
+        }
+    }
+    // assert(nJobsScheduled == nPreviouslyOwnedScheduled + nNewJobsScheduled); TODO
+    std::cout << "Scheduled " << nPreviouslyOwnedScheduled << " out of " << nPreviouslyOwned << " existing jobs." << std::endl;
+    std::cout << "Scheduled " << nNewJobsScheduled << " out of " << nNewJobs << " of new jobs." << std::endl;
+
+    return totalGain;
+}
+
+bool BotPlaner::applySolution() {
+    /* apply solution */
+    for (int p = 0; p < mPlaneStates.size(); p++) {
+        int planeId = mPlaneStates[p].planeId;
+
+        /* kill existing flight plans */
+        GameMechanic::killFlightPlanFrom(qPlayer, planeId, mScheduleFromTime.getDate(), mScheduleFromTime.getHour());
+
+        auto &bestSolution = mPlaneStates[p].currentSolution;
+
+        SLONG oldGain = Helper::calculateScheduleGain(qPlayer, planeId);
+        applySolutionForPlane(planeId, bestSolution);
+        SLONG newGain = Helper::calculateScheduleGain(qPlayer, planeId);
+        std::cout << qPlanes[planeId].Name << ": Improved gain " << oldGain << " => " << newGain << std::endl;
+
+#ifdef PRINT_DETAIL
+        const auto &qPlane = qPlanes[planeId];
+        std::cout << "Schedule of plane " << qPlane.Name << std::endl;
+        printSolution(bestSolution, mJobList);
+#endif
+    }
+    return true;
+}
diff --git a/BotPlaner.h b/BotPlaner.h
new file mode 100644
index 0000000..ebd89d9
--- /dev/null
+++ b/BotPlaner.h
@@ -0,0 +1,236 @@
+#ifndef BOT_PLANER_H_
+#define BOT_PLANER_H_
+
+#include "compat.h"
+
+#include <cassert>
+#include <climits>
+#include <deque>
+#include <string>
+#include <unordered_map>
+#include <vector>
+
+extern const int kAvailTimeExtra;
+extern const int kDurationExtra;
+extern const int kScheduleForNextDays;
+
+class PlaneTime {
+  public:
+    PlaneTime() = default;
+    PlaneTime(int date, int time) : mDate(date), mTime(time) { normalize(); }
+
+    int getDate() const { return mDate; }
+    int getHour() const { return mTime; }
+
+    PlaneTime &operator+=(int delta) {
+        mTime += delta;
+        normalize();
+        return *this;
+    }
+
+    PlaneTime &operator-=(int delta) {
+        mTime -= delta;
+        normalize();
+        return *this;
+    }
+    PlaneTime operator+(int delta) const {
+        PlaneTime t = *this;
+        t += delta;
+        return t;
+    }
+    PlaneTime operator-(int delta) const {
+        PlaneTime t = *this;
+        t -= delta;
+        return t;
+    }
+    bool operator==(const PlaneTime &other) const { return (mDate == other.mDate && mTime == other.mTime); }
+    bool operator!=(const PlaneTime &other) const { return (mDate != other.mDate || mTime != other.mTime); }
+    bool operator>(const PlaneTime &other) const {
+        if (mDate == other.mDate) {
+            return (mTime > other.mTime);
+        }
+        return (mDate > other.mDate);
+    }
+    bool operator>=(const PlaneTime &other) const {
+        if (mDate == other.mDate) {
+            return (mTime >= other.mTime);
+        }
+        return (mDate > other.mDate);
+    }
+    bool operator<(const PlaneTime &other) const { return other > *this; }
+    bool operator<=(const PlaneTime &other) const { return other >= *this; }
+    void setDate(int date) {
+        mDate = date;
+        mTime = 0;
+    }
+
+  private:
+    void normalize() {
+        while (mTime >= 24) {
+            mTime -= 24;
+            mDate++;
+        }
+        while (mTime < 0) {
+            mTime += 24;
+            mDate--;
+        }
+    }
+    int mDate{0};
+    int mTime{0};
+};
+
+class Graph {
+  public:
+    struct Node {
+        int jobIdx{-1};
+        int premium{0};
+        int duration{0};
+        int earliest{0};
+        int latest{INT_MAX};
+        std::vector<int> bestNeighbors;
+    };
+
+    struct Edge {
+        int cost{-1};
+        int duration{-1};
+    };
+
+    struct NodeState {
+        /* both algos: */
+        PlaneTime availTime{};
+        PlaneTime startTime{};
+        int cameFrom{-1};
+        /* algo 1 only: */
+        bool visitedThisTour{false};
+        int numVisited{0};
+        int outIdx{0};
+        /* algo 2 only: */
+        int nextNode{-1};
+    };
+
+    Graph(int numPlanes, int numJobs) : nPlanes(numPlanes), nNodes(numPlanes + numJobs), nodeInfo(nNodes), adjMatrix(nNodes), nodeState(nNodes) {
+        for (int i = 0; i < nNodes; i++) {
+            adjMatrix[i].resize(nNodes);
+        }
+    }
+
+    void resetNodes() {
+        for (int i = 0; i < nNodes; i++) {
+            nodeState[i] = {};
+        }
+    }
+
+    int nPlanes;
+    int nNodes;
+    std::vector<Node> nodeInfo;
+    std::vector<std::vector<Edge>> adjMatrix;
+    std::vector<NodeState> nodeState;
+};
+
+class BotPlaner {
+  public:
+    enum class JobOwner { Planned, PlannedFreight, Backlog, BacklogFreight, TravelAgency, LastMinute, Freight, International, InternationalFreight };
+    struct JobScheduled {
+        JobScheduled(int idx, PlaneTime a, PlaneTime b) : jobIdx(idx), start(a), end(b) {}
+        int jobIdx{};
+        PlaneTime start;
+        PlaneTime end;
+    };
+    struct Solution {
+        Solution() = default;
+        Solution(int p) : totalPremium(p) {}
+        std::deque<JobScheduled> jobs;
+        int totalPremium{0};
+    };
+
+    BotPlaner() = default;
+    BotPlaner(PLAYER &player, const CPlanes &planes, JobOwner jobOwner, std::vector<int> intJobSource);
+
+    int planFlights(const std::vector<int> &planeIdsInput, bool bUseImprovedAlgo);
+    bool applySolution();
+
+  private:
+    struct PlaneState {
+        /* static data */
+        int planeId{-1};
+        int planeTypeId{-1};
+        int currentCity{-1};
+        /* both algos: */
+        PlaneTime currentTime{};
+        Solution currentSolution{0};
+        /* algo 1 only: */
+        std::vector<int> bJobIdAssigned;
+        /* algo 2 only: */
+        int currentNode{-1};
+        int currentPremium{0};
+        int currentCost{0};
+    };
+
+    struct FlightJob {
+        FlightJob(int i, int j, CAuftrag a, JobOwner o) : id(i), sourceId(j), auftrag(a), owner(o) { assert(i >= 0x1000000); }
+        bool wasTaken() const {
+            return owner == JobOwner::Planned || owner == JobOwner::PlannedFreight || owner == JobOwner::Backlog || owner == JobOwner::BacklogFreight;
+        }
+        bool isFreight() const {
+            return owner == JobOwner::PlannedFreight || owner == JobOwner::Freight || owner == JobOwner::InternationalFreight ||
+                   owner == JobOwner::BacklogFreight;
+        }
+
+        int id{};
+        int sourceId{-1};
+        CAuftrag auftrag;
+        JobOwner owner;
+        /* both algos: */
+        int assignedtoPlaneId{-1};
+        /* algo 1 only: */
+        std::vector<int> bPlaneTypeEligible;
+    };
+
+    struct JobSource {
+        JobSource(CAuftraege *ptr, JobOwner o) : jobs(ptr), owner(o) {}
+        JobSource(CFrachten *ptr, JobOwner o) : freight(ptr), owner(o) {}
+        CAuftraege *jobs{nullptr};
+        CFrachten *freight{nullptr};
+        int sourceId{-1};
+        JobOwner owner{JobOwner::Backlog};
+    };
+
+    void printSolution(const Solution &solution, const std::vector<FlightJob> &list);
+    void printGraph(const std::vector<PlaneState> &planeStates, const std::vector<FlightJob> &list, const Graph &g);
+
+    /* preparation */
+    void findPlaneTypes();
+    void collectAllFlightJobs(const std::vector<int> &planeIds);
+    std::vector<Graph> prepareGraph();
+
+    /* algo 1 */
+    Solution algo1FindFlightPlan(Graph &g, int planeIdx, PlaneTime availTime, const std::vector<int> &eligibleJobIds);
+    std::pair<int, int> algo1(std::vector<Graph> &graphs);
+
+    /* algo 2 */
+    bool algo2ShiftLeft(Graph &g, int nodeToShift, int shiftT, bool commit);
+    bool algo2ShiftRight(Graph &g, int nodeToShift, int shiftT, bool commit);
+    bool algo2MakeRoom(Graph &g, int firstNode, int idx);
+    void algo2applySolutionToGraph(std::vector<Graph> &graphs);
+    int algo2FindNext(const Graph &g, PlaneState &planeState) const;
+    bool algo2AdvanceToNode(Graph &g, int planeIdx, int nextNode);
+    bool algo2Backtrack(const Graph &g, PlaneState &planeState);
+    std::pair<int, int> algo2(std::vector<Graph> &graphs);
+
+    /* apply solution */
+    bool applySolutionForPlane(int planeId, const BotPlaner::Solution &solution);
+
+    PLAYER &qPlayer;
+    JobOwner mJobOwner;
+    std::vector<int> mIntJobSource;
+    const CPlanes &qPlanes;
+    PlaneTime mScheduleFromTime;
+
+    /* state */
+    std::vector<const CPlane *> mPlaneTypeToPlane;
+    std::vector<FlightJob> mJobList;
+    std::unordered_map<int, int> mExistingJobsById;
+    std::vector<PlaneState> mPlaneStates;
+};
+
+#endif // BOT_PLANER_H_
diff --git a/BotPlanerAlgo1.cpp b/BotPlanerAlgo1.cpp
new file mode 100644
index 0000000..8f19467
--- /dev/null
+++ b/BotPlanerAlgo1.cpp
@@ -0,0 +1,251 @@
+#include "BotPlaner.h"
+
+#include "BotHelper.h"
+#include "compat_global.h"
+#include "compat_misc.h"
+
+#include <chrono>
+#include <iostream>
+
+// #define PRINT_DETAIL 1
+// #define PRINT_OVERALL 1
+
+static const int kMaxTimesVisited = 4;
+static const int kMinPremium = 1000;
+
+BotPlaner::Solution BotPlaner::algo1FindFlightPlan(Graph &g, int planeIdx, PlaneTime availTime, const std::vector<int> &eligibleJobIds) {
+    int numJobs = 0;
+    for (const auto &i : eligibleJobIds) {
+        if (i) {
+            numJobs++;
+        }
+    }
+#ifdef PRINT_DETAIL
+    std::cout << ">>> Scheduling plane " << planeIdx << " for " << numJobs << " jobs." << std::endl;
+    auto t_begin = std::chrono::steady_clock::now();
+#endif
+
+    /* simple backtracing algo */
+    int nVisited = 0;
+    PlaneTime currentTime{availTime};
+    int currentPremium = 0;
+    int currentCost = 0;
+    int currentNode = planeIdx;
+    g.resetNodes();
+
+    std::vector<Solution> solutions;
+    int bestPremium = INT_MIN;
+    int bestPremiumIdx = -1;
+    g.nodeState[currentNode].visitedThisTour = true;
+    while (currentNode >= 0) {
+        const auto &curInfo = g.nodeInfo[currentNode];
+        auto &curState = g.nodeState[currentNode];
+        curState.numVisited++;
+        if (curState.visitedThisTour == false) {
+            curState.visitedThisTour = true;
+            nVisited++;
+
+            currentPremium += curInfo.premium;
+
+            curState.availTime = currentTime;
+            if (currentTime.getDate() < curInfo.earliest) {
+                currentTime.setDate(curInfo.earliest);
+            }
+            curState.startTime = currentTime;
+
+            currentTime += curInfo.duration;
+        }
+
+#ifdef PRINT_DETAIL
+        std::cout << ">>> Now examining node " << currentNode << ", visited " << nVisited << std::endl;
+        std::cout << ">>> currentPremium: " << currentPremium << std::endl;
+        std::cout << ">>> currentCost: " << currentCost << std::endl;
+        std::cout << ">>> currentTime: " << currentTime.getDate() << ":" << currentTime.getHour() << std::endl;
+        std::cout << std::endl;
+#endif
+
+        /* advance or backtrack? */
+        bool advance = true;
+        if (currentTime.getDate() >= Sim.Date + kScheduleForNextDays) {
+            advance = false;
+        }
+        if (curState.numVisited > kMaxTimesVisited) {
+            advance = false;
+        }
+
+        /* found solution? */
+        if (nVisited == numJobs || !advance) {
+            advance = false;
+
+            solutions.emplace_back(currentPremium - currentCost);
+
+            int n = currentNode;
+            while (g.nodeState[n].cameFrom != -1) {
+                int jobIdx = g.nodeInfo[n].jobIdx;
+                assert(jobIdx >= 0);
+                solutions.back().jobs.emplace_front(jobIdx, g.nodeState[n].startTime, g.nodeState[n].startTime + g.nodeInfo[n].duration);
+                n = g.nodeState[n].cameFrom;
+            }
+
+            if (solutions.back().totalPremium > bestPremium) {
+                bestPremium = solutions.back().totalPremium;
+                bestPremiumIdx = solutions.size() - 1;
+            }
+        }
+
+        /* determine next node */
+        if (!advance) {
+            curState.outIdx = curInfo.bestNeighbors.size();
+        }
+        while (curState.outIdx < curInfo.bestNeighbors.size()) {
+            int n = curInfo.bestNeighbors[curState.outIdx];
+            assert(n >= g.nPlanes && n < g.nNodes);
+
+            int jobIdx = g.nodeInfo[n].jobIdx;
+            if (eligibleJobIds[jobIdx] == 0) {
+                curState.outIdx++;
+                continue;
+            }
+            if (g.nodeState[n].visitedThisTour) {
+                curState.outIdx++;
+                continue;
+            }
+
+            auto arrivalTime = currentTime + g.adjMatrix[currentNode][n].duration;
+            if (arrivalTime.getDate() > g.nodeInfo[n].latest) {
+                curState.outIdx++;
+                continue;
+            }
+            break;
+        }
+
+        if (curState.outIdx < curInfo.bestNeighbors.size()) {
+            /* advance to next node */
+            int nextNode = curInfo.bestNeighbors[curState.outIdx];
+            curState.outIdx++;
+
+            g.nodeState[nextNode].cameFrom = currentNode;
+            currentCost += g.adjMatrix[currentNode][nextNode].cost;
+            currentTime += g.adjMatrix[currentNode][nextNode].duration;
+            assert(g.adjMatrix[currentNode][nextNode].duration >= 0);
+
+            currentNode = nextNode;
+        } else {
+            /* no nodes left to visit, back-track */
+
+            if (currentNode < g.nPlanes) {
+                /* we are back at the start, we are done here */
+                break;
+            }
+            int prevNode = curState.cameFrom;
+
+            assert(curState.visitedThisTour == true);
+            curState.visitedThisTour = false;
+            curState.outIdx = 0;
+            nVisited--;
+
+            currentPremium -= curInfo.premium;
+            currentTime = curState.availTime;
+
+            currentCost -= g.adjMatrix[prevNode][currentNode].cost;
+            currentTime -= g.adjMatrix[prevNode][currentNode].duration;
+            assert(g.adjMatrix[prevNode][currentNode].duration >= 0);
+
+            currentNode = prevNode;
+        }
+    }
+
+#ifdef PRINT_DETAIL
+    if (bestPremiumIdx == -1) {
+        std::cout << ">>> Could not find any solution!" << std::endl;
+    } else {
+        std::cout << ">>> Found solution with premium = " << solutions[bestPremiumIdx].totalPremium << std::endl;
+    }
+
+    {
+        auto t_end = std::chrono::steady_clock::now();
+        auto delta = std::chrono::duration_cast<std::chrono::microseconds>(t_end - t_begin).count();
+        std::cout << ">>> Elapsed time algo1FindFlightPlan(): " << delta << " microseconds" << std::endl;
+    }
+#endif
+
+    if (bestPremiumIdx == -1) {
+        return {0};
+    }
+
+    return solutions[bestPremiumIdx];
+}
+
+std::pair<int, int> BotPlaner::algo1(std::vector<Graph> &graphs) {
+#ifdef PRINT_OVERALL
+    auto t_begin = std::chrono::steady_clock::now();
+#endif
+
+    /* main algo */
+    int nPlanes = mPlaneStates.size();
+    int nJobsScheduled = 0;
+    int totalDelta = 0;
+    for (int i = 0; i < mJobList.size(); i++) {
+        auto &jobState = mJobList[i];
+
+#ifdef PRINT_OVERALL
+        std::cout << "Evaluating job " << Helper::getJobName(jobState.auftrag) << std::endl;
+#endif
+
+        int bestDelta = INT_MIN;
+        int bestPlane = -1;
+        Solution bestSolution{0};
+        for (int p = 0; p < nPlanes; p++) {
+            auto &qPlaneState = mPlaneStates[p];
+            auto pt = qPlaneState.planeTypeId;
+            if (jobState.bPlaneTypeEligible[pt] == 0) {
+                continue;
+            }
+
+            qPlaneState.bJobIdAssigned[i] = 1;
+
+            auto newSolution = algo1FindFlightPlan(graphs[pt], p, qPlaneState.currentTime, qPlaneState.bJobIdAssigned);
+            int delta = newSolution.totalPremium - qPlaneState.currentSolution.totalPremium;
+            if (delta > bestDelta) {
+                bestDelta = delta;
+                bestPlane = p;
+                bestSolution = newSolution;
+            }
+            qPlaneState.bJobIdAssigned[i] = 0;
+        }
+
+        if (bestPlane != -1) {
+            auto &planeState = mPlaneStates[bestPlane];
+            if (bestDelta >= kMinPremium) {
+                planeState.bJobIdAssigned[i] = 1;
+                planeState.currentSolution = std::move(bestSolution);
+                jobState.assignedtoPlaneId = bestPlane;
+                totalDelta += bestDelta;
+                nJobsScheduled++;
+
+#ifdef PRINT_OVERALL
+                const auto &qPlane = qPlanes[planeState.planeId];
+                std::cout << "Job assigned to plane " << qPlane.Name << " (best delta: " << bestDelta << ")" << std::endl;
+            } else {
+                std::cout << "Job is not worth it (best delta: " << bestDelta << ")" << std::endl;
+#endif
+            }
+        } else {
+#ifdef PRINT_OVERALL
+            std::cout << "Cannot find plane for job " << Helper::getJobName(mJobList[i].auftrag) << std::endl;
+#endif
+        }
+    }
+
+#ifdef PRINT_OVERALL
+    {
+        auto t_end = std::chrono::steady_clock::now();
+        auto delta = std::chrono::duration_cast<std::chrono::milliseconds>(t_end - t_begin).count();
+        std::cout << "Elapsed time in total in algo1(): " << delta << " ms" << std::endl;
+    }
+#endif
+
+    hprintf("Improved gain in total by %d", totalDelta);
+
+    return {nJobsScheduled, totalDelta};
+}
diff --git a/BotPlanerAlgo2.cpp b/BotPlanerAlgo2.cpp
new file mode 100644
index 0000000..d09871e
--- /dev/null
+++ b/BotPlanerAlgo2.cpp
@@ -0,0 +1,392 @@
+#include "BotPlaner.h"
+
+#include "BotHelper.h"
+#include "compat_misc.h"
+
+#include <chrono>
+#include <iostream>
+
+#define PRINT_DETAIL 1
+#define PRINT_OVERALL 1
+
+bool BotPlaner::algo2ShiftLeft(Graph &g, int nodeToShift, int shiftT, bool commit) {
+    if (shiftT <= 0) {
+        return false;
+    }
+    std::cout << "Making room: Shifting " << Helper::getJobName(mJobList[g.nodeInfo[nodeToShift].jobIdx].auftrag) << " left by " << shiftT << std::endl;
+    int currentNode = nodeToShift;
+    auto currentTime = g.nodeState[currentNode].startTime - shiftT;
+    if (currentTime < mScheduleFromTime) {
+        return false;
+    }
+
+    while (true) {
+        auto &curState = g.nodeState[currentNode];
+        const auto &curInfo = g.nodeInfo[currentNode];
+
+        if (currentTime.getDate() < g.nodeInfo[currentNode].earliest) {
+            assert(!commit);
+            return false;
+        }
+        if (commit) {
+            curState.startTime = currentTime;
+
+            int nextNode = curState.nextNode;
+            if (nextNode != -1) {
+                auto available = currentTime + curInfo.duration + g.adjMatrix[currentNode][nextNode].duration;
+                g.nodeState[nextNode].availTime = available;
+            }
+        }
+
+        int prevNode = curState.cameFrom;
+        if (prevNode == -1) {
+            break;
+        }
+
+        const auto &prevInfo = g.nodeInfo[prevNode];
+        auto &prevState = g.nodeState[prevNode];
+
+        currentTime -= g.adjMatrix[prevNode][currentNode].duration;
+        assert(g.adjMatrix[prevNode][currentNode].duration >= 0);
+
+        currentTime -= prevInfo.duration;
+
+        if (currentTime >= prevState.startTime) {
+            break;
+        }
+
+        if (currentTime.getDate() < prevInfo.earliest) {
+            assert(!commit);
+            return false;
+        }
+
+        if (commit) {
+            prevState.startTime = currentTime;
+        }
+
+        currentNode = prevNode;
+    }
+    return true;
+}
+bool BotPlaner::algo2ShiftRight(Graph &g, int nodeToShift, int shiftT, bool commit) {
+    if (shiftT <= 0) {
+        return false;
+    }
+    std::cout << "Making room: Shifting " << Helper::getJobName(mJobList[g.nodeInfo[nodeToShift].jobIdx].auftrag) << " right by " << shiftT << std::endl;
+    int currentNode = nodeToShift;
+
+    auto currentTime = g.nodeState[currentNode].startTime + shiftT;
+    if (currentTime.getDate() > g.nodeInfo[currentNode].latest) {
+        assert(!commit);
+        return false;
+    }
+    if (commit) {
+        g.nodeState[currentNode].startTime = currentTime;
+    }
+
+    while (g.nodeState[currentNode].nextNode != -1) {
+        auto &curState = g.nodeState[currentNode];
+        int nextNode = curState.nextNode;
+        const auto &nextInfo = g.nodeInfo[nextNode];
+        auto &nextState = g.nodeState[nextNode];
+
+        currentTime += g.adjMatrix[currentNode][nextNode].duration;
+        assert(g.adjMatrix[currentNode][nextNode].duration >= 0);
+        if (commit) {
+            nextState.availTime = currentTime;
+        }
+
+        if (currentTime <= nextState.startTime) {
+            break;
+        }
+
+        if (currentTime.getDate() > nextInfo.latest) {
+            assert(!commit);
+            return false;
+        }
+
+        if (commit) {
+            nextState.startTime = currentTime;
+        }
+
+        currentTime += nextInfo.duration;
+
+        currentNode = nextNode;
+    }
+    return true;
+}
+
+bool BotPlaner::algo2MakeRoom(Graph &g, int firstNode, int idx) {
+    int currentNode = firstNode;
+    while (idx > 0) {
+        idx--;
+        currentNode = g.nodeState[currentNode].nextNode;
+        if (currentNode < 0) {
+            return false;
+        }
+    }
+    if (currentNode <= g.nPlanes) {
+        return false;
+    }
+
+    int shiftLeft = 1;
+    int shiftRight = 1;
+    int prevNode = g.nodeState[currentNode].cameFrom;
+    if (prevNode > g.nPlanes) {
+        while (shiftLeft < 24 && algo2ShiftLeft(g, prevNode, shiftLeft, false)) {
+            shiftLeft++;
+        }
+    }
+    while (shiftRight < 24 && algo2ShiftRight(g, currentNode, shiftRight, false)) {
+        shiftRight++;
+    }
+    if (shiftLeft == 1 && shiftRight == 1) {
+        return false;
+    }
+    std::cout << "make room: maximum shift: " << shiftLeft - 1 << ", " << shiftRight - 1 << std::endl;
+    algo2ShiftLeft(g, prevNode, shiftLeft - 1, true);
+    algo2ShiftRight(g, currentNode, shiftRight - 1, true);
+    return true;
+}
+
+void BotPlaner::algo2applySolutionToGraph(std::vector<Graph> &graphs) {
+    for (int p = 0; p < mPlaneStates.size(); p++) {
+        auto &qPlaneState = mPlaneStates[p];
+        const auto &qPlane = qPlanes[qPlaneState.planeId];
+        auto pt = qPlaneState.planeTypeId;
+        auto &g = graphs[pt];
+        const auto &qFlightPlan = qPlane.Flugplan.Flug;
+        int autoFlightDuration = -1;
+
+        qPlaneState.currentNode = p;
+
+        Helper::printFlightJobs(qPlayer, qPlane);
+
+        for (int d = 0; d < qFlightPlan.AnzEntries(); d++) {
+            const auto &qFPE = qFlightPlan[d];
+            if (qFPE.ObjectType <= 0) {
+                break;
+            }
+            Helper::printFPE(qFPE);
+            if (PlaneTime{qFPE.Startdate, qFPE.Startzeit} < mScheduleFromTime) {
+                hprintf("Continue, too early");
+                continue;
+            }
+
+            if (qFPE.ObjectType == 2) {
+                hprintf("is job");
+                auto it = mExistingJobsById.find(qFPE.ObjectId);
+                if (it == mExistingJobsById.end()) {
+                    redprintf("BotPlaner::planFlights(): Unknown job in flight plan: %ld", qFPE.ObjectId);
+                    continue;
+                }
+                int currentNode = qPlaneState.currentNode;
+                int nextNode = it->second + g.nPlanes;
+                if (currentNode >= 2) {
+                    hprintf("current node:");
+                    Helper::printJob(mJobList[currentNode - 2].auftrag);
+                }
+                hprintf("next node:");
+                Helper::printJob(mJobList[nextNode - 2].auftrag);
+                algo2AdvanceToNode(g, p, nextNode);
+
+                /* check duration of any previous automatic flight */
+                if (autoFlightDuration != -1 && (autoFlightDuration + kDurationExtra) != g.adjMatrix[currentNode][nextNode].duration) {
+                    redprintf("BotPlaner::planFlights(): Duration of automatic flight does not match before FPE: %ld", qFPE.ObjectId);
+                }
+                autoFlightDuration = -1;
+            } else if (qFPE.ObjectType == 3) {
+                hprintf("is automatic");
+                assert(autoFlightDuration == -1);
+                autoFlightDuration = 24 * (qFPE.Landedate - qFPE.Startdate) + (qFPE.Landezeit - qFPE.Startzeit);
+            } /* TODO: Fracht */
+        }
+    }
+}
+
+int BotPlaner::algo2FindNext(const Graph &g, PlaneState &planeState) const {
+    auto currentNode = planeState.currentNode;
+    const auto &curInfo = g.nodeInfo[currentNode];
+
+    /* determine next node for plane */
+    int outIdx = 0;
+    while (outIdx < curInfo.bestNeighbors.size()) {
+        int n = curInfo.bestNeighbors[outIdx];
+        assert(n >= g.nPlanes && n < g.nNodes);
+
+        int jobIdx = g.nodeInfo[n].jobIdx;
+        if (mJobList[jobIdx].assignedtoPlaneId != -1) {
+            outIdx++;
+            continue;
+        }
+
+        auto arrivalTime = planeState.currentTime + g.adjMatrix[currentNode][n].duration;
+        if (arrivalTime.getDate() > g.nodeInfo[n].latest) {
+            outIdx++;
+            continue;
+        }
+        break;
+    }
+    if (outIdx == curInfo.bestNeighbors.size()) {
+        return -1;
+    }
+
+    return curInfo.bestNeighbors[outIdx];
+}
+
+bool BotPlaner::algo2AdvanceToNode(Graph &g, int planeIdx, int nextNode) {
+    assert(nextNode >= g.nPlanes && nextNode < g.nNodes);
+
+    auto &qPlaneState = mPlaneStates[planeIdx];
+    auto currentNode = qPlaneState.currentNode;
+    auto &curState = g.nodeState[currentNode];
+    const auto &nextInfo = g.nodeInfo[nextNode];
+    auto &nextState = g.nodeState[nextNode];
+
+#ifdef PRINT_DETAIL
+    std::cout << ">>> Now examining node " << currentNode << std::endl;
+    std::cout << ">>> currentPremium: " << qPlaneState.currentPremium << std::endl;
+    std::cout << ">>> currentCost: " << qPlaneState.currentCost << std::endl;
+    std::cout << ">>> currentTime: " << qPlaneState.currentTime.getDate() << ":" << qPlaneState.currentTime.getHour() << std::endl;
+    std::cout << std::endl;
+#endif
+
+    /* edge */
+    qPlaneState.currentCost += g.adjMatrix[currentNode][nextNode].cost;
+    qPlaneState.currentTime += g.adjMatrix[currentNode][nextNode].duration;
+    assert(g.adjMatrix[currentNode][nextNode].duration >= 0);
+
+    /* job premium */
+    qPlaneState.currentPremium += nextInfo.premium;
+
+    /* job duration */
+    nextState.availTime = qPlaneState.currentTime;
+    if (qPlaneState.currentTime.getDate() < nextInfo.earliest) {
+        qPlaneState.currentTime.setDate(nextInfo.earliest);
+    }
+    nextState.startTime = qPlaneState.currentTime;
+    qPlaneState.currentTime += nextInfo.duration;
+
+    /* assign job */
+    assert(mJobList[nextInfo.jobIdx].assignedtoPlaneId == -1);
+    mJobList[nextInfo.jobIdx].assignedtoPlaneId = planeIdx;
+
+    if (curState.nextNode != -1) {
+        nextState.nextNode = curState.nextNode;
+        g.nodeState[nextState.nextNode].cameFrom = nextNode;
+        std::cout << "Node " << nextNode << " is inserted after " << currentNode << " and before " << curState.nextNode << std::endl;
+    } else {
+        std::cout << "Node " << nextNode << " is inserted after " << currentNode << " and is the last node" << std::endl;
+    }
+
+    curState.nextNode = nextNode;
+    nextState.cameFrom = currentNode;
+    qPlaneState.currentNode = nextNode;
+    return true;
+}
+
+bool BotPlaner::algo2Backtrack(const Graph &g, PlaneState &planeState) {
+    auto currentNode = planeState.currentNode;
+    const auto &curInfo = g.nodeInfo[currentNode];
+    auto &curState = g.nodeState[currentNode];
+
+    /* go one node back */
+    int prevNode = curState.cameFrom;
+    if (prevNode < 0) {
+        return false;
+    }
+
+    /* job premium */
+    planeState.currentPremium -= curInfo.premium;
+
+    /* when was plane available? */
+    planeState.currentTime = curState.availTime;
+
+    /* edge */
+    planeState.currentCost -= g.adjMatrix[prevNode][currentNode].cost;
+    planeState.currentTime -= g.adjMatrix[prevNode][currentNode].duration;
+    assert(g.adjMatrix[prevNode][currentNode].duration >= 0);
+
+    /* unassign job */
+    assert(mJobList[curInfo.jobIdx].assignedtoPlaneId != -1);
+    mJobList[curInfo.jobIdx].assignedtoPlaneId = -1;
+
+    planeState.currentNode = prevNode;
+    return true;
+}
+
+std::pair<int, int> BotPlaner::algo2(std::vector<Graph> &graphs) {
+#ifdef PRINT_OVERALL
+    auto t_begin = std::chrono::steady_clock::now();
+#endif
+
+    for (auto &g : graphs) {
+        g.resetNodes();
+    }
+
+    /* apply existing solution to graph and plane state */
+    algo2applySolutionToGraph(graphs);
+
+    /* main algo */
+    int nPlanes = mPlaneStates.size();
+    int nJobsScheduled = 0;
+    int totalDelta = 0;
+    /*for (int planeId = 0; planeId < nPlanes; planeId++) {
+        mPlaneStates[planeId].currentNode = planeId;
+    }*/
+
+    bool scheduledNewJob = true;
+    static int nodeIdx = 0;
+    while (scheduledNewJob) {
+        scheduledNewJob = false;
+
+        // for (int planeIdx = 0; planeIdx < nPlanes; planeIdx++) {
+        int planeIdx = 0;
+        auto &qPlaneState = mPlaneStates[planeIdx];
+        auto pt = qPlaneState.planeTypeId;
+        auto &g = graphs[pt];
+
+        for (int pass = 0; pass < 1; pass++) {
+            std::cout << "Shifting @node " << nodeIdx << std::endl;
+            algo2MakeRoom(g, planeIdx, nodeIdx++); // TODO
+            /*int nextNode = algo2FindNext(g, qPlaneState);
+            if (nextNode != -1) {
+                algo2AdvanceToNode(g, planeIdx, nextNode);
+            }*/
+        }
+        //}
+    }
+
+#ifdef PRINT_OVERALL
+    {
+        auto t_end = std::chrono::steady_clock::now();
+        auto delta = std::chrono::duration_cast<std::chrono::milliseconds>(t_end - t_begin).count();
+        std::cout << "Elapsed time in total in algo2(): " << delta << " ms" << std::endl;
+    }
+#endif
+
+    hprintf("Improved gain in total by %d", totalDelta);
+
+    /* generate solution */
+    for (auto &g : graphs) {
+        for (int p = 0; p < g.nPlanes; p++) {
+            int node = g.nodeState[p].nextNode;
+            if (node == -1) {
+                continue;
+            }
+            auto &qPlaneState = mPlaneStates[p];
+            qPlaneState.currentSolution = {qPlaneState.currentPremium - qPlaneState.currentCost};
+            auto &qJobList = qPlaneState.currentSolution.jobs;
+            while (node != -1) {
+                int jobIdx = g.nodeInfo[node].jobIdx;
+                assert(p == mJobList[jobIdx].assignedtoPlaneId);
+
+                qJobList.emplace_front(jobIdx, g.nodeState[node].startTime, g.nodeState[node].startTime + g.nodeInfo[node].duration);
+
+                node = g.nodeState[node].nextNode;
+            }
+        }
+    }
+
+    return {nJobsScheduled, totalDelta};
+}
diff --git a/Fracht.cpp b/Fracht.cpp
new file mode 100644
index 0000000..6f2b15d
--- /dev/null
+++ b/Fracht.cpp
@@ -0,0 +1,635 @@
+//============================================================================================
+// Fracht.cpp : Der Fracht Schalter (neu im Add-On)
+//============================================================================================
+#include "compat.h"
+#include "compat_global.h"
+#include "compat_misc.h"
+
+extern SLONG PlayerMaxPassagiere;
+extern SLONG PlayerMaxLength;
+extern SLONG PlayerMinPassagiere;
+extern SLONG PlayerMinLength;
+
+void CalcPlayerMaximums(bool bForce = false);
+
+//--------------------------------------------------------------------------------------------
+// Legt Städte fest: (AreaType: 0=Europa-Europa, 1=Region-gleicher Region, 2=alles
+//--------------------------------------------------------------------------------------------
+void CFracht::RandomCities(SLONG AreaType, SLONG HomeCity, TEAKRAND *pRand) {
+    SLONG TimeOut = 0;
+
+    do {
+        switch (AreaType) {
+        // Region-Gleiche Region:
+        case 0: {
+            SLONG Area = 1 + pRand->Rand(4);
+            VonCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(Area, pRand));
+            NachCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(Area, pRand));
+        } break;
+
+            // Europa:
+        case 1:
+            VonCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(Cities[Sim.HomeAirportId].Areacode, pRand));
+            NachCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(Cities[Sim.HomeAirportId].Areacode, pRand));
+            switch (pRand->Rand(2)) {
+            case 0:
+                VonCity = HomeCity;
+                break;
+            case 1:
+                NachCity = HomeCity;
+                break;
+            default:
+                hprintf("Fracht.cpp: Default case should not be reached.");
+            }
+            break;
+
+            // Irgendwas:
+        case 2:
+            VonCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(pRand));
+            NachCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(pRand));
+            break;
+
+            // Die ersten Tage:
+        case 4:
+            VonCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(Cities[Sim.HomeAirportId].Areacode, pRand));
+            NachCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(Cities[Sim.HomeAirportId].Areacode, pRand));
+            switch (pRand->Rand(2)) {
+            case 0:
+                VonCity = HomeCity;
+                break;
+            case 1:
+                NachCity = HomeCity;
+                break;
+            default:
+                hprintf("Fracht.cpp: Default case should not be reached.");
+            }
+            break;
+        default:
+            hprintf("Fracht.cpp: Default case should not be reached.");
+        }
+
+        TimeOut++;
+
+        if (VonCity < 0x1000000) {
+            VonCity = Cities.GetIdFromIndex(VonCity);
+        }
+        if (NachCity < 0x1000000) {
+            NachCity = Cities.GetIdFromIndex(NachCity);
+        }
+
+        if (TimeOut > 300 && VonCity != NachCity) {
+            break;
+        }
+    } while (VonCity == NachCity || (AreaType == 4 && Cities.CalcDistance(VonCity, NachCity) > 10000000));
+}
+
+//--------------------------------------------------------------------------------------------
+// Fügt einen neuen Auftrag für den Spielbeginn ein:
+//--------------------------------------------------------------------------------------------
+void CFracht::RefillForBegin(SLONG AreaType, TEAKRAND *pRand) {
+    SLONG TimeOut = 0;
+
+    InPlan = 0;
+    Okay = 1;
+
+too_large:
+    if (Sim.Difficulty == DIFF_ADDON03 && pRand->Rand(100) > 25) {
+        NachCity = Sim.KrisenCity;
+
+        do {
+            VonCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(pRand));
+        } while (VonCity == ULONG(Sim.KrisenCity));
+    } else {
+        do {
+            RandomCities(AreaType, Sim.HomeAirportId, pRand);
+
+            VonCity = Sim.HomeAirportId;
+
+            if (Sim.Difficulty == DIFF_ADDON03 && pRand->Rand(100) > 25) {
+                NachCity = Sim.KrisenCity;
+            }
+            if (Sim.Difficulty == DIFF_ADDON03 && VonCity == ULONG(Sim.KrisenCity)) {
+                continue;
+            }
+        } while (VonCity == NachCity || Cities.CalcDistance(VonCity, NachCity) > 5000000);
+    }
+
+    Date = UWORD(Sim.Date);
+    BisDate = UWORD(Sim.Date);
+    Tons = 30;
+    InPlan = 0;
+    Praemie = ((CalculateFlightCostNoTank(VonCity, NachCity, 8000, 700)) + 99) / 100 * 130;
+    Strafe = Praemie / 2 * 100 / 100;
+
+    SLONG Type = pRand->Rand(100);
+
+    // Typ A = Normal, Gewinn möglich, etwas Strafe
+    if (Type >= 0 && Type < 50) {
+    }
+    // Typ B = Hoffmann, Gewinn möglich, keine Strafe
+    else if (Type >= 50 && Type < 60) {
+        BisDate = UWORD(Sim.Date + 6);
+    }
+    // Typ C = Zeit knapp, viel Gewinn, viel Strafe
+    else if (Type >= 70 && Type < 95) {
+        Praemie *= 2;
+        Strafe = Praemie * 2;
+        BisDate = UWORD(Sim.Date + 1);
+    }
+    // Typ E = Glücksfall, viel Gewinn, keine Strafe
+    else if (Type >= 95 && Type < 100) {
+        Praemie *= 2;
+        Strafe = 0;
+    }
+
+    if (AreaType == 1) {
+        Praemie = Praemie * 3 / 2;
+    }
+    if (AreaType == 2) {
+        Praemie = Praemie * 8 / 5;
+    }
+    if (Date != BisDate) {
+        Praemie = Praemie * 4 / 5;
+    }
+
+    if (NachCity == ULONG(Sim.KrisenCity) && Sim.Difficulty == DIFF_ADDON03) {
+        Praemie = 0;
+        Strafe /= 2;
+    }
+
+    TimeOut++;
+
+    if ((Cities.CalcDistance(VonCity, NachCity) > PlayerMaxLength) && TimeOut < 80) {
+        goto too_large;
+    }
+
+    if ((Cities.CalcDistance(VonCity, NachCity) > PlayerMinLength) && TimeOut < 60) {
+        goto too_large;
+    }
+
+    if ((Cities.CalcDistance(VonCity, NachCity) > PlayerMaxLength)) {
+        Strafe = 0;
+        Praemie = Praemie * 2;
+        Date = static_cast<UWORD>(Sim.Date);
+        BisDate = Date + 5;
+    }
+
+    TonsOpen = TonsLeft = Tons;
+}
+
+//--------------------------------------------------------------------------------------------
+// Fügt einen neuen Auftrag ein:
+//--------------------------------------------------------------------------------------------
+void CFracht::Refill(SLONG AreaType, TEAKRAND *pRnd) {
+    SLONG TimeOut = 0;
+
+    InPlan = 0;
+    Okay = 1;
+
+too_large:
+    if (Sim.Difficulty == DIFF_ADDON03 && pRnd->Rand(100) > 25) {
+        NachCity = Sim.KrisenCity;
+
+        do {
+            VonCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(pRnd));
+        } while (VonCity == ULONG(Sim.KrisenCity));
+    } else {
+        RandomCities(AreaType, Sim.HomeAirportId, pRnd);
+    }
+
+    Tons = 30;
+    Date = UWORD(Sim.Date + 1 + pRnd->Rand(3));
+    BisDate = Date;
+    InPlan = 0;
+
+    // Kopie dieser Formel auch bei Last-Minute
+    Praemie = ((CalculateFlightCostNoTank(VonCity, NachCity, 8000, 700)) + 99) / 100 * 105;
+    Strafe = Praemie / 2 * 100 / 100;
+
+    if (pRnd->Rand(5) == 4) {
+        BisDate += ((pRnd->Rand(5)));
+    }
+
+    SLONG Type = pRnd->Rand(100);
+
+    // Typ A = Normal, Gewinn möglich, etwas Strafe
+    if (Type >= 0 && Type < 50) {
+    }
+    // Typ B = Hoffmann, Gewinn möglich
+    else if (Type >= 50 && Type < 60) {
+        Date = UWORD(Sim.Date);
+        BisDate = UWORD(Sim.Date + 4 + pRnd->Rand(3));
+    }
+    // Typ C = Zeit knapp, viel Gewinn, viel Strafe
+    else if (Type >= 70 && Type < 80) {
+        Praemie *= 2;
+        Strafe = Praemie * 2;
+        BisDate = Date = UWORD(Sim.Date + 1);
+    }
+    // Typ D = Betrug, kein Gewinn möglich, etwas Strafe
+    else if (Type >= 80 && Type < 95) {
+        Praemie /= 2;
+    }
+    // Typ E = Glücksfall, viel Gewinn, keine Strafe
+    else if (Type >= 95 && Type < 100) {
+        Praemie *= 2;
+        Strafe = 0;
+    }
+
+    Type = pRnd->Rand(100);
+
+    if (Type == 0) {
+        Tons = 1;
+        Praemie = Praemie * 4;
+        Strafe = Praemie * 4;
+    } else if (Type < 15 || (Sim.Date < 4 && Type < 30) || (Sim.Date < 8 && Type < 20) || (Sim.Difficulty == DIFF_TUTORIAL && Type < 70)) {
+        Tons = 15;
+        Praemie = Praemie * 3 / 4;
+    } else if (Type < 40 || Sim.Difficulty == DIFF_TUTORIAL) {
+        Tons = 30;
+        /* Praemie bleibt gleich */
+    } else if (Type < 70) {
+        Tons = 40;
+        Praemie = Praemie * 5 / 4;
+    } else if (Type < 90) {
+        Tons = 60;
+        Praemie = Praemie * 6 / 4;
+    } else {
+        Tons = 100;
+        Praemie = Praemie * 7 / 4;
+    }
+
+    if (AreaType == 1) {
+        Praemie = Praemie * 3 / 2;
+    }
+    if (AreaType == 2) {
+        Praemie = Praemie * 8 / 5;
+    }
+    if (Date != BisDate) {
+        Date = static_cast<UWORD>(Sim.Date);
+        Praemie = Praemie * 4 / 5;
+    }
+
+    if (NachCity == ULONG(Sim.KrisenCity) && Sim.Difficulty == DIFF_ADDON03) {
+        Praemie = 0;
+        Strafe /= 2;
+    }
+
+    if (Tons > 80) {
+        Praemie *= 5;
+    } else if (Tons > 60) {
+        Praemie *= 4;
+    } else if (Tons > 30) {
+        Praemie *= 3;
+    }
+
+    if ((Cities.CalcDistance(VonCity, NachCity) > PlayerMaxLength) && TimeOut++ < 100) {
+        goto too_large;
+    }
+
+    TonsOpen = TonsLeft = Tons;
+}
+
+//--------------------------------------------------------------------------------------------
+// Passt der Auftrag in ein Flugzeug von der Sorte?
+//--------------------------------------------------------------------------------------------
+BOOL CFracht::FitsInPlane(const CPlane &Plane) const {
+    if (Cities.CalcDistance(VonCity, NachCity) > Plane.ptReichweite * 1000) {
+        return (FALSE);
+    }
+    if (Cities.CalcFlugdauer(VonCity, NachCity, Plane.ptGeschwindigkeit) >= 24) {
+        return (FALSE);
+    }
+
+    return (TRUE);
+}
+
+//============================================================================================
+// CFrachten::
+//============================================================================================
+// Fügt eine Reihe von neuen Aufträgen ein:
+//============================================================================================
+void CFrachten::Fill() {
+
+    CalcPlayerMaximums();
+
+    ReSize(6);
+    FillAlbum();
+
+    SLONG c = 0;
+    for (auto &f : *this) {
+        f.Refill(c / 2, &Random);
+        c++;
+    }
+
+    if (Sim.Difficulty == DIFF_ATFS10 && Sim.Date >= 25 && Sim.Date <= 35) {
+        for (auto &f : *this) {
+            f.Praemie = -1;
+        }
+    }
+}
+
+//--------------------------------------------------------------------------------------------
+// Fügt einen neuen Auftrag ein:
+//--------------------------------------------------------------------------------------------
+void CFrachten::Refill(SLONG Minimum) {
+    SLONG Anz = AnzEntries();
+
+    CalcPlayerMaximums();
+
+    ReSize(6);
+    FillAlbum();
+
+    SLONG c = 0;
+    for (auto &f : *this) {
+        if (Anz <= 0) {
+            break;
+        }
+        if (f.Praemie < 0) {
+            if (Sim.Date < 5 && c < 5) {
+                f.Refill(4, &Random);
+            } else if (Sim.Date < 10 && c < 3) {
+                f.Refill(4, &Random);
+            } else {
+                f.Refill(c / 2, &Random);
+            }
+
+            Anz--;
+        }
+        c++;
+    }
+
+    for (auto &f : *this) {
+        if (Anz <= 0) {
+            break;
+        }
+        if (f.Praemie != -1) {
+            Minimum--;
+        }
+    }
+
+    c = 0;
+    for (auto &f : *this) {
+        if (Anz <= 0) {
+            break;
+        }
+        if (f.Praemie < 0 && Minimum > 0) {
+            if (Sim.Date < 5 && c < 5) {
+                f.Refill(4, &Random);
+            } else if (Sim.Date < 10 && c < 3) {
+                f.Refill(4, &Random);
+            } else {
+                f.Refill(c / 2, &Random);
+            }
+
+            Minimum--;
+        }
+        c++;
+    }
+
+    if (Sim.Difficulty == DIFF_ATFS10 && Sim.Date >= 25 && Sim.Date <= 35) {
+        for (auto &f : *this) {
+            f.Praemie = -1;
+        }
+    }
+}
+
+//--------------------------------------------------------------------------------------------
+// Returns the number of open Order flights which are due today:
+//--------------------------------------------------------------------------------------------
+SLONG CFrachten::GetNumDueToday() {
+    SLONG Anz = 0;
+
+    for (auto &f : *this) {
+        if (f.BisDate >= Sim.Date) {
+            if (f.TonsOpen > 0 && f.BisDate == Sim.Date) {
+                Anz++;
+            }
+        }
+    }
+
+    return (Anz);
+}
+
+//--------------------------------------------------------------------------------------------
+// Returns the number of open Order flights which still must be planned:
+//--------------------------------------------------------------------------------------------
+SLONG CFrachten::GetNumOpen() {
+    SLONG Anz = 0;
+
+    for (auto &f : *this) {
+        if (f.BisDate >= Sim.Date) {
+            if (f.TonsOpen > 0) {
+                Anz++;
+            }
+        }
+    }
+
+    return (Anz);
+}
+
+//--------------------------------------------------------------------------------------------
+//
+//--------------------------------------------------------------------------------------------
+void CFracht::RefillForAusland(SLONG AreaType, SLONG CityNum, TEAKRAND *pRandom) {
+    SLONG TimeOut = 0;
+
+    InPlan = 0;
+    Okay = 1;
+
+    if (CityNum < 0x1000000) {
+        CityNum = Cities.GetIdFromIndex(CityNum);
+    }
+
+too_large:
+    do {
+        VonCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(pRandom));
+        NachCity = Cities.GetIdFromIndex(Cities.GetRandomUsedIndex(pRandom));
+        switch (pRandom->Rand(2)) {
+        case 0:
+            VonCity = CityNum;
+            break;
+        case 1:
+            NachCity = CityNum;
+            break;
+        default:
+            hprintf("Fracht.cpp: Default case should not be reached.");
+        }
+    } while (VonCity == NachCity || (AreaType == 4 && Cities.CalcDistance(VonCity, NachCity) > 10000000));
+
+    Tons = 30;
+    Date = UWORD(Sim.Date + 1 + pRandom->Rand(3));
+    BisDate = Date;
+    InPlan = 0;
+
+    // Kopie dieser Formel auch bei Last-Minute
+    Praemie = ((CalculateFlightCostNoTank(VonCity, NachCity, 8000, 700)) + 99) / 100 * 105;
+    Strafe = Praemie / 2 * 100 / 100;
+
+    if (pRandom->Rand(5) == 4) {
+        BisDate += ((pRandom->Rand(5)));
+    }
+
+    SLONG Type = pRandom->Rand(100);
+
+    // Typ A = Normal, Gewinn möglich, etwas Strafe
+    if (Type >= 0 && Type < 50) {
+    }
+    // Typ B = Hoffmann, Gewinn möglich
+    else if (Type >= 50 && Type < 60) {
+        Date = UWORD(Sim.Date);
+        BisDate = UWORD(Sim.Date + 4 + pRandom->Rand(3));
+    }
+    // Typ C = Zeit knapp, viel Gewinn, viel Strafe
+    else if (Type >= 70 && Type < 80) {
+        Praemie *= 2;
+        Strafe = Praemie * 2;
+        BisDate = Date = UWORD(Sim.Date + 1);
+    }
+    // Typ D = Betrug, kein Gewinn möglich, etwas Strafe
+    else if (Type >= 80 && Type < 95) {
+        Praemie /= 2;
+    }
+    // Typ E = Glücksfall, viel Gewinn, keine Strafe
+    else if (Type >= 95 && Type < 100) {
+        Praemie *= 2;
+        Strafe = 0;
+    }
+
+    Type = pRandom->Rand(100);
+
+    if (Type == 0) {
+        Tons = 1;
+        Praemie = Praemie * 4;
+        Strafe = Praemie * 4;
+    } else if (Type < 15 || (Sim.Date < 4 && Type < 30) || (Sim.Date < 8 && Type < 20) || (Sim.Difficulty == DIFF_TUTORIAL && Type < 70)) {
+        Tons = 15;
+        Praemie = Praemie * 3 / 4;
+    } else if (Type < 40 || Sim.Difficulty == DIFF_TUTORIAL) {
+        Tons = 30;
+        /* Praemie bleibt gleich */
+    } else if (Type < 70) {
+        Tons = 40;
+        Praemie = Praemie * 5 / 4;
+    } else if (Type < 90) {
+        Tons = 60;
+        Praemie = Praemie * 6 / 4;
+    } else {
+        Tons = 100;
+        Praemie = Praemie * 7 / 4;
+    }
+
+    if (AreaType == 1) {
+        Praemie = Praemie * 3 / 2;
+    }
+    if (AreaType == 2) {
+        Praemie = Praemie * 8 / 5;
+    }
+    if (Date != BisDate) {
+        Date = static_cast<UWORD>(Sim.Date);
+        Praemie = Praemie * 4 / 5;
+    }
+
+    if (NachCity == ULONG(Sim.KrisenCity) && Sim.Difficulty == DIFF_ADDON03) {
+        Praemie = 0;
+        Strafe /= 2;
+    }
+
+    if (Tons > 80) {
+        Praemie *= 5;
+    } else if (Tons > 60) {
+        Praemie *= 4;
+    } else if (Tons > 30) {
+        Praemie *= 3;
+    }
+
+    if ((Cities.CalcDistance(VonCity, NachCity) > PlayerMaxLength) && TimeOut++ < 100) {
+        goto too_large;
+    }
+
+    TonsOpen = TonsLeft = Tons;
+}
+
+//--------------------------------------------------------------------------------------------
+//
+//--------------------------------------------------------------------------------------------
+void CFrachten::RefillForAusland(SLONG CityNum, SLONG Minimum) {
+    SLONG Anz = min(AnzEntries(), AuslandsFRefill[CityNum]);
+
+    CalcPlayerMaximums();
+
+    ReSize(6);
+    FillAlbum();
+
+    SLONG c = 0;
+    for (auto &f : *this) {
+        if (Anz <= 0) {
+            break;
+        }
+        if (f.Praemie <= 0) {
+            if (Sim.Date < 5 && c < 5) {
+                f.RefillForAusland(4, CityNum, &Random);
+            } else if (Sim.Date < 10 && c < 3) {
+                f.RefillForAusland(4, CityNum, &Random);
+            } else {
+                f.RefillForAusland(c / 2, CityNum, &Random);
+            }
+
+            Anz--;
+        }
+        c++;
+    }
+
+    for (auto &f : *this) {
+        if (Anz <= 0) {
+            break;
+        }
+        if (f.Praemie != 0) {
+            Minimum--;
+        }
+    }
+
+    c = 0;
+    for (auto &f : *this) {
+        if (Anz <= 0) {
+            break;
+        }
+        if (f.Praemie <= 0 && Minimum > 0) {
+            if (Sim.Date < 5 && c < 5) {
+                f.RefillForAusland(4, CityNum, &Random);
+            } else if (Sim.Date < 10 && c < 3) {
+                f.RefillForAusland(4, CityNum, &Random);
+            } else {
+                f.RefillForAusland(c / 2, CityNum, &Random);
+            }
+
+            Minimum--;
+        }
+        c++;
+    }
+
+    AuslandsFRefill[CityNum] = 0;
+}
+
+//--------------------------------------------------------------------------------------------
+//
+//--------------------------------------------------------------------------------------------
+void CFrachten::FillForAusland(SLONG CityNum) {
+
+    CalcPlayerMaximums();
+
+    ReSize(6); // ex:10
+    FillAlbum();
+
+    SLONG c = 0;
+    for (auto &f : *this) {
+        if (Sim.Date < 5 && c < 5) {
+            f.RefillForAusland(4, CityNum, &Random);
+        } else if (Sim.Date < 10 && c < 3) {
+            f.RefillForAusland(4, CityNum, &Random);
+        } else {
+            f.RefillForAusland(c / 2, CityNum, &Random);
+        }
+        c++;
+    }
+}
diff --git a/GameMechanic.cpp b/GameMechanic.cpp
new file mode 100644
index 0000000..8d2afef
--- /dev/null
+++ b/GameMechanic.cpp
@@ -0,0 +1,290 @@
+#include "GameMechanic.h"
+
+#include "compat_global.h"
+#include "compat_misc.h"
+
+bool GameMechanic::takeFlightJob(PLAYER &qPlayer, SLONG jobId, SLONG &outObjectId) {
+    outObjectId = -1;
+    if (!ReisebueroAuftraege.IsInAlbum(jobId)) {
+        redprintf("GameMechanic::takeFlightJob: Invalid jobId (%ld).", jobId);
+        return false;
+    }
+
+    auto &qAuftrag = ReisebueroAuftraege[jobId];
+    if (qAuftrag.Praemie <= 0) {
+        return false;
+    }
+    if (qPlayer.Auftraege.GetNumFree() < 3) {
+        qPlayer.Auftraege.ReSize(qPlayer.Auftraege.AnzEntries() + 10);
+    }
+
+    outObjectId = (qPlayer.Auftraege += qAuftrag);
+
+    qAuftrag.Praemie = -1000;
+
+    return true;
+}
+
+bool GameMechanic::takeLastMinuteJob(PLAYER &qPlayer, SLONG jobId, SLONG &outObjectId) {
+    outObjectId = -1;
+    if (!LastMinuteAuftraege.IsInAlbum(jobId)) {
+        redprintf("GameMechanic::takeLastMinuteJob: Invalid jobId (%ld).", jobId);
+        return false;
+    }
+
+    auto &qAuftrag = LastMinuteAuftraege[jobId];
+    if (qAuftrag.Praemie <= 0) {
+        return false;
+    }
+    if (qPlayer.Auftraege.GetNumFree() < 3) {
+        qPlayer.Auftraege.ReSize(qPlayer.Auftraege.AnzEntries() + 10);
+    }
+
+    outObjectId = (qPlayer.Auftraege += qAuftrag);
+
+    qAuftrag.Praemie = -1000;
+
+    return true;
+}
+
+bool GameMechanic::takeFreightJob(PLAYER &qPlayer, SLONG jobId, SLONG &outObjectId) {
+    outObjectId = -1;
+    if (!gFrachten.IsInAlbum(jobId)) {
+        redprintf("GameMechanic::takeFreightJob: Invalid jobId (%ld).", jobId);
+        return false;
+    }
+
+    auto &qAuftrag = gFrachten[jobId];
+    if (qAuftrag.Praemie <= 0) {
+        return false;
+    }
+    if (qPlayer.Frachten.GetNumFree() < 3) {
+        qPlayer.Frachten.ReSize(qPlayer.Auftraege.AnzEntries() + 10);
+    }
+
+    outObjectId = (qPlayer.Frachten += qAuftrag);
+
+    qAuftrag.Praemie = -1000;
+
+    return true;
+}
+
+bool GameMechanic::takeInternationalFlightJob(PLAYER &qPlayer, SLONG cityId, SLONG jobId, SLONG &outObjectId) {
+    outObjectId = -1;
+    if (cityId < 0 || cityId >= AuslandsAuftraege.size()) {
+        redprintf("GameMechanic::takeInternationalFlightJob: Invalid cityId (%ld).", cityId);
+        return false;
+    }
+    if (!AuslandsAuftraege[cityId].IsInAlbum(jobId)) {
+        redprintf("GameMechanic::takeInternationalFlightJob: Invalid jobId (%ld).", jobId);
+        return false;
+    }
+
+    auto &qAuftrag = AuslandsAuftraege[cityId][jobId];
+    if (qAuftrag.Praemie <= 0) {
+        return false;
+    }
+    if (qPlayer.Auftraege.GetNumFree() < 3) {
+        qPlayer.Auftraege.ReSize(qPlayer.Auftraege.AnzEntries() + 10);
+    }
+
+    outObjectId = (qPlayer.Auftraege += qAuftrag);
+
+    qAuftrag.Praemie = -1000;
+
+    return true;
+}
+
+bool GameMechanic::takeInternationalFreightJob(PLAYER &qPlayer, SLONG cityId, SLONG jobId, SLONG &outObjectId) {
+    outObjectId = -1;
+    if (cityId < 0 || cityId >= AuslandsFrachten.size()) {
+        redprintf("GameMechanic::takeInternationalFreightJob: Invalid cityId (%ld).", cityId);
+        return false;
+    }
+    if (!AuslandsFrachten[cityId].IsInAlbum(jobId)) {
+        redprintf("GameMechanic::takeInternationalFreightJob: Invalid jobId (%ld).", jobId);
+        return false;
+    }
+
+    auto &qFracht = AuslandsFrachten[cityId][jobId];
+    if (qFracht.Praemie <= 0) {
+        return false;
+    }
+    if (qPlayer.Frachten.GetNumFree() < 3) {
+        qPlayer.Frachten.ReSize(qPlayer.Frachten.AnzEntries() + 10);
+    }
+
+    outObjectId = (qPlayer.Frachten += qFracht);
+
+    qFracht.Praemie = -1000;
+
+    return true;
+}
+
+bool GameMechanic::killFlightJob(PLAYER &qPlayer, SLONG par1, bool payFine) {
+    if (!qPlayer.Auftraege.IsInAlbum(par1)) {
+        redprintf("GameMechanic::killFlightJob: Invalid par1 (%ld).", par1);
+        return false;
+    }
+
+    qPlayer.Auftraege -= par1;
+
+    return true;
+}
+
+bool GameMechanic::killFreightJob(PLAYER &qPlayer, SLONG par1, bool payFine) {
+    if (!qPlayer.Frachten.IsInAlbum(par1)) {
+        redprintf("GameMechanic::killFreightJob: Invalid par1 (%ld).", par1);
+        return false;
+    }
+
+    // qPlayer.Frachten-= par1;
+    qPlayer.Frachten[par1].Okay = -1;
+    qPlayer.Frachten[par1].InPlan = -1;
+
+    return true;
+}
+
+bool GameMechanic::killFlightPlan(PLAYER &qPlayer, SLONG planeId) { return killFlightPlanFrom(qPlayer, planeId, Sim.Date, Sim.GetHour() + 2); }
+
+bool GameMechanic::killFlightPlanFrom(PLAYER &qPlayer, SLONG planeId, SLONG date, SLONG hours) {
+    if (!qPlayer.Planes.IsInAlbum(planeId)) {
+        redprintf("GameMechanic::killFlightPlanFrom: Invalid planeId (%ld).", planeId);
+        return false;
+    }
+    if (date < Sim.Date) {
+        redprintf("GameMechanic::killFlightPlanFrom: Date must not be in the past (%ld).", date);
+        return false;
+    }
+    if (hours < 0) {
+        redprintf("GameMechanic::killFlightPlanFrom: Offset must not be negative (%ld).", hours);
+        return false;
+    }
+    if (date == Sim.Date && hours <= Sim.GetHour() + 1) {
+        hprintf("GameMechanic::killFlightPlanFrom: Increasing hours to current time + 2 (was %ld).", hours);
+        hours = Sim.GetHour() + 2;
+    }
+
+    CFlugplan &qPlan = qPlayer.Planes[planeId].Flugplan;
+
+    for (SLONG c = qPlan.Flug.AnzEntries() - 1; c >= 0; c--) {
+        auto &qFPE = qPlan.Flug[c];
+        if (qFPE.ObjectType != 0) {
+            if (qFPE.Startdate > date || (qFPE.Startdate == date && qFPE.Startzeit >= hours)) {
+                qFPE.ObjectType = 0;
+            }
+        }
+    }
+
+    qPlan.UpdateNextFlight();
+    qPlan.UpdateNextStart();
+
+    qPlayer.UpdateAuftragsUsage();
+    qPlayer.UpdateFrachtauftragsUsage();
+    qPlayer.Planes[planeId].CheckFlugplaene(qPlayer.PlayerNum, FALSE);
+
+    return true;
+}
+
+bool GameMechanic::refillFlightJobs(SLONG cityNum) {
+    if (cityNum < 0 || cityNum >= AuslandsAuftraege.size()) {
+        redprintf("GameMechanic::refillFlightJobs: Invalid cityNum (%ld).", cityNum);
+        return false;
+    }
+
+    AuslandsAuftraege[cityNum].RefillForAusland(cityNum);
+    AuslandsFrachten[cityNum].RefillForAusland(cityNum);
+
+    return true;
+}
+
+bool GameMechanic::planFlightJob(PLAYER &qPlayer, SLONG planeID, SLONG objectID, SLONG date, SLONG time) {
+    if (!qPlayer.Auftraege.IsInAlbum(objectID)) {
+        redprintf("GameMechanic::planFlightJob: Invalid job index (%ld).", objectID);
+        return false;
+    }
+    if (objectID < 0x1000000) {
+        objectID = qPlayer.Auftraege.GetIdFromIndex(objectID);
+    }
+    return _planFlightJob(qPlayer, planeID, objectID, 2, date, time);
+}
+bool GameMechanic::planFreightJob(PLAYER &qPlayer, SLONG planeID, SLONG objectID, SLONG date, SLONG time) {
+    if (!qPlayer.Frachten.IsInAlbum(objectID)) {
+        redprintf("GameMechanic::planFreightJob: Invalid job index (%ld).", objectID);
+        return false;
+    }
+    if (objectID < 0x1000000) {
+        objectID = qPlayer.Frachten.GetIdFromIndex(objectID);
+    }
+    return _planFlightJob(qPlayer, planeID, objectID, 4, date, time);
+}
+bool GameMechanic::planRouteJob(PLAYER &qPlayer, SLONG planeID, SLONG objectID, SLONG date, SLONG time) {
+    if (!Routen.IsInAlbum(objectID)) {
+        redprintf("GameMechanic::planRouteJob: Invalid job index (%ld).", objectID);
+        return false;
+    }
+    if (objectID < 0x1000000) {
+        objectID = Routen.GetIdFromIndex(objectID);
+    }
+    return _planFlightJob(qPlayer, planeID, objectID, 1, date, time);
+}
+bool GameMechanic::_planFlightJob(PLAYER &qPlayer, SLONG planeID, SLONG objectID, SLONG objectType, SLONG date, SLONG time) {
+    if (!qPlayer.Planes.IsInAlbum(planeID)) {
+        redprintf("GameMechanic::_planFlightJob: Invalid plane index (%ld).", objectID);
+        return false;
+    }
+    if (date < Sim.Date) {
+        redprintf("GameMechanic::_planFlightJob: Invalid day (too early, %ld).", date);
+        return false;
+    }
+    if (date >= Sim.Date + 7) {
+        redprintf("GameMechanic::_planFlightJob: Invalid day (too late, %ld).", date);
+        return false;
+    }
+    if (time < 0 || (date == Sim.Date && time < Sim.GetHour() + 2)) {
+        redprintf("GameMechanic::_planFlightJob: Invalid time (too early, %ld).", time);
+        return false;
+    }
+    if (time >= 24) {
+        redprintf("GameMechanic::_planFlightJob: Invalid time (%ld).", time);
+        return false;
+    }
+
+    auto &qPlane = qPlayer.Planes[planeID];
+    if (qPlane.Problem != 0) {
+        redprintf("GameMechanic::_planFlightJob: Plane %s has a problem for the next %ld hours", (LPCTSTR)qPlane.Name, qPlane.Problem);
+        return false;
+    }
+
+    auto lastIdx = qPlane.Flugplan.Flug.AnzEntries() - 1;
+    CFlugplanEintrag &fpe = qPlane.Flugplan.Flug[lastIdx];
+
+    fpe.ObjectType = objectType;
+    fpe.ObjectId = objectID;
+    fpe.Okay = 0;
+    fpe.Startdate = date;
+    fpe.Startzeit = time;
+
+    if (objectType == 1) {
+        //fpe.Ticketpreis = qPlayer.RentRouten.RentRouten[Routen(objectID)].Ticketpreis;
+        //fpe.TicketpreisFC = qPlayer.RentRouten.RentRouten[Routen(objectID)].TicketpreisFC;
+    }
+
+    fpe.FlightChanged();
+    if (objectType != 4) {
+        fpe.CalcPassengers(qPlayer.PlayerNum, qPlane);
+    }
+    fpe.PArrived = 0;
+
+    qPlane.Flugplan.UpdateNextFlight();
+    qPlane.Flugplan.UpdateNextStart();
+    qPlane.CheckFlugplaene(qPlayer.PlayerNum);
+
+    if (objectType == 2) {
+        qPlayer.UpdateAuftragsUsage();
+    } else if (objectType == 4) {
+        qPlayer.UpdateFrachtauftragsUsage();
+    }
+
+    return true;
+}
\ No newline at end of file
diff --git a/GameMechanic.h b/GameMechanic.h
new file mode 100644
index 0000000..e5ebc3d
--- /dev/null
+++ b/GameMechanic.h
@@ -0,0 +1,28 @@
+#ifndef GAMEMECHANIC_H_
+#define GAMEMECHANIC_H_
+
+#include "compat.h"
+
+class GameMechanic {
+  public:
+    /* Flights */
+    static bool takeFlightJob(PLAYER &qPlayer, SLONG jobId, SLONG &outObjectId);
+    static bool takeLastMinuteJob(PLAYER &qPlayer, SLONG jobId, SLONG &outObjectId);
+    static bool takeFreightJob(PLAYER &qPlayer, SLONG jobId, SLONG &outObjectId);
+    static bool canCallInternational(PLAYER &qPlayer, SLONG cityId);
+    static bool takeInternationalFlightJob(PLAYER &qPlayer, SLONG cityId, SLONG jobId, SLONG &outObjectId);
+    static bool takeInternationalFreightJob(PLAYER &qPlayer, SLONG cityId, SLONG jobId, SLONG &outObjectId);
+    static bool killFlightJob(PLAYER &qPlayer, SLONG par1, bool payFine);
+    static bool killFreightJob(PLAYER &qPlayer, SLONG par1, bool payFine);
+    static bool killFlightPlan(PLAYER &qPlayer, SLONG par1);
+    static bool killFlightPlanFrom(PLAYER &qPlayer, SLONG planeId, SLONG date, SLONG hours);
+    static bool refillFlightJobs(SLONG cityNum);
+    static bool planFlightJob(PLAYER &qPlayer, SLONG planeID, SLONG objectID, SLONG date, SLONG time);
+    static bool planFreightJob(PLAYER &qPlayer, SLONG planeID, SLONG objectID, SLONG date, SLONG time);
+    static bool planRouteJob(PLAYER &qPlayer, SLONG planeID, SLONG objectID, SLONG date, SLONG time);
+
+  private:
+    static bool _planFlightJob(PLAYER &qPlayer, SLONG planeID, SLONG objectID, SLONG objectType, SLONG date, SLONG time);
+};
+
+#endif // GAMEMECHANIC_H_
\ No newline at end of file
diff --git a/compat.h b/compat.h
new file mode 100644
index 0000000..bd978dc
--- /dev/null
+++ b/compat.h
@@ -0,0 +1,331 @@
+#ifndef COMPAT_H_
+#define COMPAT_H_
+
+#include "compat_album.h"
+#include "defines.h"
+
+class CPlane;
+
+class CEinheit  // 0 = km
+{                    // 1 = km/h
+  public:            // 2 = m
+    CString Name;    // 3 = kN
+    DOUBLE Faktor{}; // 4 = l
+                     // 5 = l/h
+  public:            // 6 = DM
+    char *bString(SLONG Value) const;
+};
+
+//--------------------------------------------------------------------------------------------
+// Die gemieteten Gates: (in Schedule.cpp)
+//--------------------------------------------------------------------------------------------
+class /**/ CGate {
+  public:
+    SLONG Nummer{}; // Nummer auf Flughafen (0 bis n)
+    SLONG Miete{};  // Monatsmiete in DM
+};
+
+class /**/ CGates {
+  public:
+    BUFFER_V<CGate> Gates;
+    BUFFER_V<UBYTE> Auslastung{24 * 7}; // Für 2x alle 24 Stunden der Uhr: Wie viele sind belegt?
+    SLONG NumRented{};
+};
+
+class CPlaneType {
+  public:
+    CString Name;              // Der Name des Flugzeuges
+    __int64 NotizblockPhoto{}; // Photos für den Notizblock
+    SLONG AnzPhotos{};         // Zahl der Photos
+    SLONG FirstMissions{};     // Ist erst verfügbar ab Mission x
+    SLONG FirstDay{};          //...und auch dort erst ab Tag y
+
+    // Technische Beschreibung
+  public:
+    CString Hersteller;      // Textstring, z.B. "Boing"
+    SLONG Erstbaujahr{};     // Zahl, z.B. 1980
+    SLONG Passagiere{};      // Maximale Zahl der Passagiere (ein erste Klasse Passagier verbraucht 2 Plätze)
+    SLONG Reichweite{};      // Reichweite in km
+    SLONG Geschwindigkeit{}; // in km/h
+    SLONG Spannweite{};      // in m
+    SLONG Laenge{};          // in m
+    SLONG Hoehe{};           // in m
+    SLONG Startgewicht{};    // maximales Startgewicht
+    CString Triebwerke;      // Als Textstring
+    SLONG Schub{};           // in lb
+    SLONG AnzPiloten{};      // Piloten und Co-Piloten
+    SLONG AnzBegleiter{};    // Zahl der Stewardessen
+    SLONG Tankgroesse{};     // Kerosin in l
+    SLONG Verbrauch{};       // Kerosin in l/h
+    SLONG Preis{};           // Der Neupreis in DM
+    FLOAT Wartungsfaktor{};  // Faktor für die Wartungskosten
+    CString Kommentar;       // Ggf. allgemeines über diese Maschine
+};
+
+class CPlaneTypes : public ALBUM_V<CPlaneType> {
+  public:
+    CPlaneTypes() : ALBUM_V<CPlaneType>("PlaneTypes") {}
+    CPlaneTypes(const CString &TabFilename);
+    void ReInit(const CString &TabFilename);
+    ULONG GetRandomExistingType(TEAKRAND *pRand);
+};
+
+class CAuftrag {
+  public:
+    ULONG VonCity{};     // bezeichnet eine Stadt
+    ULONG NachCity{};    // bezeichnet eine Stadt
+    ULONG Personen{};    // So viele müssen in die Maschine passen
+    UWORD Date{};        // Vertragsbeginn
+    UWORD BisDate{};     // Vertragsende
+    SBYTE InPlan{};      // 0=Nix, -1=Durchgeführt, 1=1x im Plan
+    SBYTE Okay{};        // 0=Nix, -1=Durchgeführt, 1=1x im Plan
+    SLONG Praemie{};     // Prämie bei Erfüllung
+    SLONG Strafe{};      // Strafe bei Versagen
+    BOOL bUhrigFlight{}; // Von Uhrig in Auftrag gegeben?
+
+    CAuftrag() = default;
+    CAuftrag(ULONG VonCity, ULONG NachCity, ULONG Personen, UWORD Date, SLONG Praemie, SLONG Strafe);
+    CAuftrag(ULONG VonCity, ULONG NachCity, ULONG Personen, UWORD Date);
+    CAuftrag(char *VonCity, char *NachCity, ULONG Personen, UWORD Date, SLONG Praemie, SLONG Strafe);
+    CAuftrag(char *VonCity, char *NachCity, ULONG Personen, UWORD Date);
+
+    void RandomCities(SLONG AreaType, SLONG HomeCity, TEAKRAND *pRandom);
+    void RefillForLastMinute(SLONG AreaType, TEAKRAND *pRandom);
+    void RefillForReisebuero(SLONG AreaType, TEAKRAND *pRandom);
+    void RefillForBegin(SLONG AreaType, TEAKRAND *pRandom);
+    void RefillForAusland(SLONG AreaType, SLONG CityNum, TEAKRAND *pRandom);
+    void RefillForUhrig(SLONG AreaType, TEAKRAND *pRandom);
+    BOOL FitsInPlane(const CPlane &Plane) const;
+};
+
+class CAuftraege : public ALBUM_V<CAuftrag> {
+  public:
+    TEAKRAND Random;
+
+  public:
+    CAuftraege() : ALBUM_V<CAuftrag>("Auftraege") {}
+    void FillForLastMinute(void);
+    void RefillForLastMinute(SLONG Minimum = 0);
+    void FillForReisebuero(void);
+    void RefillForReisebuero(SLONG Minimum = 0);
+    void FillForAusland(SLONG CityNum);
+    void RefillForAusland(SLONG CityNum, SLONG Minimum = 0);
+    SLONG GetNumOpen(void);
+    SLONG GetNumDueToday(void);
+};
+
+class CFracht {
+  public:
+    ULONG VonCity{};  // bezeichnet eine Stadt
+    ULONG NachCity{}; // bezeichnet eine Stadt
+    SLONG Tons{};     // So viele Tonnen müssen insgesamt geflogen werden
+    SLONG TonsOpen{}; // So viele Tonnen sind weder geflogen, noch im Flugplan verplant
+    SLONG TonsLeft{}; // So viele Tonnen müssen noch geflogen werden
+    UWORD Date{};     // Vertragsbeginn
+    UWORD BisDate{};  // Vertragsende
+    SBYTE InPlan{};   // 0=Nix, -1=Durchgeführt, 1=1x im Plan
+    SBYTE Okay{};     // 0=Nix, -1=Durchgeführt, 1=1x im Plan
+    SLONG Praemie{};  // Prämie bei Erfüllung
+    SLONG Strafe{};   // Strafe bei Versagen
+
+    CFracht() = default;
+    CFracht(ULONG VonCity, ULONG NachCity, SLONG Tons, ULONG Personen, UWORD Date, SLONG Praemie, SLONG Strafe);
+    CFracht(ULONG VonCity, ULONG NachCity, SLONG Tons, ULONG Personen, UWORD Date);
+    CFracht(char *VonCity, char *NachCity, SLONG Tons, ULONG Personen, UWORD Date, SLONG Praemie, SLONG Strafe);
+    CFracht(char *VonCity, char *NachCity, SLONG Tons, ULONG Personen, UWORD Date);
+
+    void RandomCities(SLONG AreaType, SLONG HomeCity, TEAKRAND *pRand);
+    void RefillForBegin(SLONG AreaType, TEAKRAND *pRand);
+    void Refill(SLONG AreaType, TEAKRAND *pRnd);
+    void RefillForAusland(SLONG AreaType, SLONG CityNum, TEAKRAND *pRandom);
+    BOOL FitsInPlane(const CPlane &Plane) const;
+    BOOL IsValid() const { return Praemie > 0; };
+};
+
+class CFrachten : public ALBUM_V<CFracht> {
+  public:
+    TEAKRAND Random;
+
+  public:
+    CFrachten() : ALBUM_V<CFracht>("Fracht") {}
+
+    void Fill(void);
+    void Refill(SLONG Minimum = 0);
+    SLONG GetNumOpen(void);
+    void RefillForAusland(SLONG CityNum, SLONG Minimum = 0);
+    void FillForAusland(SLONG CityNum);
+    SLONG GetNumDueToday(void);
+};
+
+class CRoute {
+  public:
+    BOOL bNewInDeluxe{}; // wird nicht serialisiert
+    SLONG Ebene{};       // 1=fein; 2=grob
+    ULONG VonCity{};     // bezeichnet eine Stadt
+    ULONG NachCity{};    // bezeichnet eine Stadt
+    SLONG Miete{};
+    DOUBLE Faktor{}; // Attraktivität der Route
+    SLONG Bedarf{};  // Soviele Leute wollen heute fliegen
+};
+
+class CRouten : public ALBUM_V<CRoute> {
+  public:
+    CRouten() : ALBUM_V<CRoute>("Routen") {}
+};
+
+class CFlugplanEintrag {
+  public:
+    UBYTE Okay{};             // 0=Auftrag Okay 1=falscher Tag, 2=schon durchgeführt, 3=Passagiere passen nicht
+    UBYTE HoursBefore{};      // So viele Stunden vor dem Start wurde der Flug festgelegt
+    UWORD Passagiere{};       // Zahl der belegten Sitzplätze (Normal)
+    UWORD PassagiereFC{};     // Zahl der belegten Sitzplätze (in der ersten Klasse)
+    UWORD PArrived{};         // Zahl Passagiere, die schon im Flughafen sind
+    SLONG Gate{-1};           //-1 = kein Gate frei ==> Flugfeld; -2=externer Hafen
+    UBYTE GateWarning{FALSE}; // Warnung, daß ein anderer Flug zu dieser Zeit Probleme macht
+    ULONG VonCity{};          // bezeichnet eine Stadt
+    ULONG NachCity{};         // bezeichnet eine Stadt
+    SLONG Startzeit{};        // Zu diesem Zeitpunkt (0-24h) beginnt dieser Eintrag
+    SLONG Landezeit{};        // Zu diesem Zeitpunkt (0-24h) landet das Flugzeug
+    SLONG Startdate{};        // Referenz auf Sim.Date
+    SLONG Landedate{};        // Referenz auf Sim.Date
+    SLONG ObjectType{};       // 0=Nix 1=Route 2=Auftrag 3=Automatik 4=Fracht
+    SLONG ObjectId{-1};       // Bezeichnet Auftrag oder -1
+    SLONG Ticketpreis{};      // Ticketpreis für Routen
+    SLONG TicketpreisFC{};    // Ticketpreis für Routen (Erste Klasse)
+    
+    CFlugplanEintrag() = default;
+    void CalcPassengers(SLONG PlayerNum, CPlane &qPlane);
+    void FlightChanged(void);
+    SLONG GetEinnahmen(SLONG PlayerNum, const CPlane &qPlane) const;
+};
+
+class CFlugplan {
+  public:
+    SLONG StartCity{};               // Hier beginnt der Flugplan
+    BUFFER_V<CFlugplanEintrag> Flug; // Eine Zeile des Flugplans
+    SLONG NextFlight{-1};            // Aktueller; sonst nächster Flug
+    SLONG NextStart{-1};             // Verweis auf den nächsten, startenden Flug
+
+  public:
+    CFlugplan() {
+        Flug.ReSize(10 * 6); // Maximal 10 Flüge pro Tag
+        for (SLONG c = Flug.AnzEntries() - 1; c >= 0; c--) {
+            Flug[c].ObjectType = 0;
+        }
+    }
+    void UpdateNextFlight(void);
+    void UpdateNextStart(void);
+};
+
+class CPlane {
+  public:
+    CString Name{"noname"};    // Der Name des Flugzeuges
+    SLONG Ort{};               //-1=Landend; -2=Startend; -5 in der Luft; sonst Stadt
+    ULONG TypeId{};            // referenziert CPlaneType oder ist -1
+    CFlugplan Flugplan;        // Der Flugplan
+    SLONG MaxPassagiere{}, MaxPassagiereFC{}; // Soviele Leute passen bei der derzeiten Konfiguration rein
+    SLONG Problem{};           // 0 oder Anzahl der Stunden bis das Flugzeug kein Problem mehr hat
+    SLONG ptPassagiere{};      // Maximale Zahl der Passagiere (ein erste Klasse Passagier verbraucht 2 Plätze)
+    SLONG ptReichweite{};      // Reichweite in km
+    SLONG ptGeschwindigkeit{}; // in km/h
+    SLONG ptVerbrauch{};       // Kerosin in l/h
+
+    CPlane() = default;
+    CPlane(const CString &Name, ULONG TypeId, UBYTE Zustand, SLONG Baujahr);
+    void CheckFlugplaene(SLONG PlayerNum, BOOL Sort = TRUE, BOOL PlanGates = TRUE);
+
+    BOOL operator>(const CPlane &p) const { return (Name > p.Name); }
+    BOOL operator<(const CPlane &p) const { return (Name < p.Name); }
+};
+
+class CPlanes : public ALBUM_V<CPlane> {
+  public:
+    CPlanes() : ALBUM_V<CPlane>("Planes") {}
+    BOOL IsPlaneNameInUse(const CString &PlaneName);
+};
+
+class CPlaneNames {
+  private:
+    BUFFER_V<CString> NameBuffer1;
+    BUFFER_V<CString> NameBuffer2;
+
+  public:
+    CPlaneNames() = default;
+    CPlaneNames(const CString &TabFilename);
+    void ReInit(const CString &TabFilename);
+    CString GetRandom(TEAKRAND *pRnd);
+    CString GetUnused(TEAKRAND *pRnd);
+};
+
+class CITY {
+  public:
+    CITY(CString n, CString k) : Name(n), Kuerzel(k) {}
+    CString Name;    // z.B. "Rio de Janeiro"
+    SLONG Areacode{};// 1=Europa, 2=Amerika, 3=Afrika-Indien, 4=Asien&Ozeanien
+    CString Kuerzel; // aktuelles kuerzel
+    CPoint GlobusPosition; // Die Position auf dem Globus
+};
+
+class CITIES : public ALBUM_V<CITY> {
+  public:
+    BUFFER_V<SLONG> HashTable;
+
+  public:
+    CITIES() : ALBUM_V<CITY>("Cities") {}
+    SLONG CalcDistance(SLONG CityId1, SLONG CityId2);
+    SLONG CalcFlugdauer(SLONG CityId1, SLONG CityId2, SLONG Speed);
+    SLONG GetRandomUsedIndex(TEAKRAND *pRand = NULL);
+    SLONG GetRandomUsedIndex(SLONG AreaCode, TEAKRAND *pRand = NULL);
+    ULONG GetIdFromName(const char *Name);
+    ULONG GetIdFromNames(const char *Name, ...);
+};
+
+class PLAYER {
+  public:
+    SLONG PlayerNum{}; // Seine Nummer
+    BOOL IsOut;        // Ist der Spieler aus dem Spiel?
+    UBYTE Owner{};     // Spieler=0, Computergegner=1, Netzwerkgegner=2
+
+    CPlanes Planes;       // Flugzeuge, die der Spieler besitzt
+    CAuftraege Auftraege; // Verträge die er für Flüge abgeschlossen hat
+    CFrachten Frachten;   // Verträge die er für Flüge abgeschlossen hat
+    CGates Gates;         // Die Gates (immer CheckIn + Abflug) die gemietet wurden
+
+    ULONG BuyPlane(ULONG PlaneTypeId, TEAKRAND *pRnd);
+    void UpdateAuftragsUsage(void);
+    void UpdateFrachtauftragsUsage(void);
+    void PlanGates(void);
+};
+
+class PLAYERS {
+  public:
+    SLONG AnzPlayers;
+    BUFFER_V<PLAYER> Players;
+    
+    PLAYERS() {
+        AnzPlayers = 4;
+        Players.ReSize(AnzPlayers);
+
+        for (SLONG c = 0; c < AnzPlayers; c++) {
+            Players[c].PlayerNum = c;
+        }
+    }
+    BOOL IsPlaneNameInUse(const CString &PlaneName);
+};
+
+struct SIM {
+    PLAYERS Players;                 // Die agierenden Personen
+    SLONG Date{};                    // Tage seit Spielbeginn
+    ULONG Time{};                    // Die Simulationszeit
+    SLONG StartWeekday{};            // An diesem Wochentag haben wir das Spiel begonnen
+    SLONG Weekday{};                 // 0-6 für Mo-So
+    SLONG Kerosin{500};              // Preis pro Liter
+    SLONG nSecOutDays{};             // 0 oder n=So viele Tage fällt das Security Office noch aus
+    SBYTE Difficulty{DIFF_FREEGAME}; // Schwierigkeitsgrad
+    SLONG HomeAirportId{};           // Id der Heimatstadt
+    SLONG KrisenCity{-1};            // Id der Stadt, wo das Erdbeben ist
+
+    SLONG GetHour() const { return (Time / 60000); }
+};
+
+#endif // COMPAT_H_
diff --git a/compat_album.h b/compat_album.h
new file mode 100644
index 0000000..775e406
--- /dev/null
+++ b/compat_album.h
@@ -0,0 +1,718 @@
+#ifndef COMPAT_ALBUM_H_
+#define COMPAT_ALBUM_H_
+
+#include "defines.h"
+
+#include <algorithm>
+#include <cassert>
+#include <chrono>
+#include <cmath>
+#include <cstdarg>
+#include <cstdio>
+#include <cstring>
+#include <string>
+#include <unordered_map>
+#include <vector>
+
+//--------------------------------------------------------------------------------------------
+// Some other basic functions
+//--------------------------------------------------------------------------------------------
+
+using std::strlen;
+class CString : public std::string {
+  public:
+    CString() = default;
+    CString(const char *str) : std::string(str) {}
+    operator const char *() const { return c_str(); }
+    SLONG GetLength() const { return length(); }
+};
+
+inline char *bprintf(char const *format, ...) {
+    static char buffer[8192];
+    va_list args;
+    va_start(args, format);
+    vsnprintf(buffer, sizeof(buffer), format, args);
+    va_end(args);
+    return buffer;
+}
+
+inline DWORD AtGetTime() {
+    std::chrono::nanoseconds now = std::chrono::steady_clock::now().time_since_epoch();
+    return std::chrono::duration_cast<std::chrono::milliseconds>(now).count();
+}
+
+/* TEXTRES for weekdays only */
+#define TOKEN_SCHED 0
+class RES {
+  public:
+    CString GetS(SLONG /*token*/, SLONG idx) const {
+        switch (idx) {
+        case 3010:
+            return "Montag";
+        case 3011:
+            return "Dienstag";
+        case 3012:
+            return "Mittwoch";
+        case 3013:
+            return "Donnerstag";
+        case 3014:
+            return "Freitag";
+        case 3015:
+            return "Samstag";
+        case 3016:
+            return "Sonntag";
+        default:
+            return "Fehler";
+        }
+    }
+};
+
+//--------------------------------------------------------------------------------------------
+// TeakLibW.h
+//--------------------------------------------------------------------------------------------
+
+extern const char *ExcAssert;
+extern const char *ExcGuardian;
+extern const char *ExcImpossible;
+extern const char *ExcNotImplemented;
+extern const char *ExcOutOfMem;
+extern const char *ExcStrangeMem;
+
+#define FNL 0, 0
+
+extern const char *ExcAlbumInsert;
+extern const char *ExcAlbumFind;
+extern const char *ExcAlbumDelete;
+extern const char *ExcXIDUnrecoverable;
+extern const char *ExcAlbumNotConsistent;
+extern const char *ExcAlbumInvalidArg;
+
+extern SLONG TeakLibW_Exception(char *, SLONG, const char *, ...);
+
+inline char *TeakStrRemoveEndingCodes(char *str, char const *codes) {
+    SLONG i = 0;
+    for (i = strlen(str) - 1; i >= 0 && (strchr(codes, str[i]) != nullptr); --i) {
+        ;
+    }
+    str[i + 1] = 0;
+    return str;
+}
+
+template <typename T> inline void Limit(T min, T &value, T max) {
+    if (value < min)
+        value = min;
+    if (value > max)
+        value = max;
+}
+
+template <typename T> inline void Swap(T &a, T &b) {
+    T c;
+    c = a;
+    a = b;
+    b = c;
+}
+
+template <typename T> inline const T &Min(const T &a, const T &b) { return (b < a) ? b : a; }
+
+template <typename T> inline const T &Max(const T &a, const T &b) { return (a < b) ? b : a; }
+
+template <typename A, typename B> inline A min(const A &a, const B &b) { return (b < a) ? b : a; }
+
+template <typename A, typename B> inline A max(const A &a, const B &b) { return (a < b) ? b : a; }
+
+template <typename T> class BUFFER_V : public std::vector<T> {
+  public:
+    BUFFER_V() = default;
+    BUFFER_V(SLONG size) : std::vector<T>(size) {}
+    void ReSize(SLONG anz) {
+        Offset = 0;
+        std::vector<T>::resize(anz);
+    }
+    SLONG AnzEntries() const { return std::vector<T>::size(); }
+    void Clear() {
+        Offset = 0;
+        std::vector<T>::clear();
+    }
+    void FillWith(T value) {
+        for (SLONG i = 0; i < std::vector<T>::size(); i++)
+            std::vector<T>::at(i) = value;
+    }
+
+    // operator T *() const { return std::vector<T>::data(); }
+    const T *getData() const { return std::vector<T>::data() + Offset; }
+    T *getData() { return std::vector<T>::data() + Offset; }
+
+    // void operator+=(SLONG rhs) { DelPointer += rhs; }
+    void incIter(SLONG i) { Offset += i; }
+    SLONG getIter() const { return Offset; }
+
+#ifdef DEBUG_ALBUM
+    T &operator[](size_t pos) { return std::vector<T>::at(pos); }
+    const T &operator[](size_t pos) const { return std::vector<T>::at(pos); };
+#endif
+
+    // keep using function names of old BUFFER class for compatibility, but
+    // make sure that std::vector<> is not directly accessed
+    void clear() { Clear(); }
+    void resize(std::size_t count) { ReSize(count); }
+    void resize(std::size_t count, const T &value) {
+        ReSize(count);
+        FillWith(value);
+    }
+
+  private:
+    SLONG Offset{0};
+};
+
+class TEAKRAND {
+  public:
+    TEAKRAND(void) { Seed = Value = 0; }
+    TEAKRAND(ULONG _Seed) { Seed = Value = _Seed; }
+
+    void SRand(ULONG _Seed) { Seed = Value = _Seed; }
+    void SRandTime(void) { Seed = Value = AtGetTime(); }
+    void Reset(void) { Value = Seed; }
+
+    UWORD Rand(void) { Value = Value * 7381 + 0x269EC3; return (UWORD(Value >> 16)); }
+    UWORD Rand(SLONG Max) { return (UWORD(Rand() % Max)); }
+    UWORD Rand(SLONG Min, SLONG Max) { return (UWORD(Rand() % (Max - Min + 1) + Min)); }
+    ULONG GetSeed(void) { return (Value); }
+
+  private:
+    ULONG Seed{};
+    ULONG Value;
+};
+
+template <typename T> class TXYZ {
+  public:
+    T x, y, z;
+
+    TXYZ() : x(), y(), z() {}
+    TXYZ(T s) : x(s), y(s), z(s) {}
+    TXYZ(T x, T y, T z) : x(x), y(y), z(z) {}
+
+    TXYZ operator+(const TXYZ &b) const { return TXYZ<T>(x + b.x, y + b.y, z + b.z); }
+
+    TXYZ operator-(const TXYZ &b) const { return TXYZ<T>(x - b.x, y - b.y, z - b.z); }
+
+    TXYZ operator*(const TXYZ &b) const { return TXYZ<T>(x * b.x, y * b.y, z * b.z); }
+
+    TXYZ operator/(const TXYZ &b) const { return TXYZ<T>(x / b.x, y / b.y, z / b.z); }
+
+    TXYZ operator*(const T &b) const { return TXYZ<T>(x * b, y * b, z * b); }
+
+    TXYZ operator/(const T &b) const { return TXYZ<T>(x / b, y / b, z / b); }
+
+    TXYZ operator-() const { return TXYZ<T>(-x, -y, -z); }
+
+    bool operator==(const TXYZ &b) const { return x == b.x && y == b.y && z == b.z; }
+
+    bool operator!=(const TXYZ &b) const { return x != b.x || y != b.y || z != b.z; }
+
+    bool operator<(const TXYZ &b) const { return x < b.x && y < b.y && z < b.z; }
+
+    bool operator>(const TXYZ &b) const { return x > b.x && y > b.y && z > b.z; }
+
+    TXYZ &operator-=(const TXYZ &b) {
+        x -= b.x;
+        y -= b.y;
+        z -= b.z;
+        return *this;
+    }
+
+    TXYZ &operator+=(const TXYZ &b) {
+        x += b.x;
+        y += b.y;
+        z += b.z;
+        return *this;
+    }
+
+    TXYZ &operator/=(const TXYZ &b) {
+        x /= b.x;
+        y /= b.y;
+        z /= b.z;
+        return *this;
+    }
+
+    TXYZ &operator*=(const TXYZ &b) {
+        x *= b.x;
+        y *= b.y;
+        z *= b.z;
+        return *this;
+    }
+
+    DOUBLE abs() const { return sqrt(x * x + y * y + z * z); }
+
+    DOUBLE operator*(const DOUBLE &b) const { return (x + y + z) * b; }
+
+    DOUBLE operator/(const DOUBLE &b) const { return (x + y + z) / b; }
+};
+typedef TXYZ<FLOAT> FXYZ;
+
+template <typename T> class ALBUM_V {
+  public:
+    /* album iter */
+
+    using element_type = std::pair<T, ULONG>;
+    class Iter {
+      public:
+        using difference_type = SLONG;
+        using value_type = T;
+        using pointer = T *;
+        using reference = T &;
+        using iterator_category = std::random_access_iterator_tag;
+
+        Iter(typename std::vector<element_type>::iterator it, std::unordered_map<ULONG, SLONG> *h) : It(it), Hash(h) {}
+        inline Iter &operator++() {
+            It++;
+            return (*this);
+        }
+        inline Iter &operator--() {
+            It--;
+            return (*this);
+        }
+        inline Iter &operator+=(SLONG i) {
+            It += i;
+            return (*this);
+        }
+        inline Iter &operator-=(SLONG i) {
+            It -= i;
+            return (*this);
+        }
+        friend Iter operator+(Iter it, SLONG i) { return Iter(it.It + i, it.Hash); }
+        friend Iter operator-(Iter it, SLONG i) { return Iter(it.It - i, it.Hash); }
+        friend Iter operator+(SLONG i, Iter it) { return Iter(it.It + i, it.Hash); }
+        friend Iter operator-(SLONG i, Iter it) { return Iter(it.It - i, it.Hash); }
+        inline difference_type operator-(Iter it) const { return It - it.It; }
+        inline reference operator*() const { return It->first; }
+        inline bool operator==(const Iter &i) const { return It == i.It; }
+        inline bool operator!=(const Iter &i) const { return It != i.It; }
+
+        inline bool operator<(const Iter &i) const { return It < i.It; }
+        inline bool operator<=(const Iter &i) const { return It <= i.It; }
+        inline bool operator>(const Iter &i) const { return It > i.It; }
+        inline bool operator>=(const Iter &i) const { return It >= i.It; }
+
+        static void swap(Iter &a, Iter &b) {
+            if (a == b) {
+                return;
+            }
+            auto *h = a.Hash;
+            if (h->end() != h->find(a.It->second)) {
+                h->at(a.It->second) += (b.It - a.It);
+            }
+            if (h->end() != h->find(b.It->second)) {
+                h->at(b.It->second) -= (b.It - a.It);
+            }
+            std::iter_swap(a.It, b.It);
+        }
+
+        bool IsInAlbum() const { return It->second != 0; }
+
+      private:
+        typename std::vector<element_type>::iterator It;
+        std::unordered_map<ULONG, SLONG> *Hash;
+    };
+    Iter begin() { return Iter(List.begin(), &Hash); }
+    Iter end() { return Iter(List.end(), &Hash); }
+
+    /* constructor */
+
+    ALBUM_V(CString str) : Name(str) {}
+
+    /* query capacity and resize */
+
+    SLONG AnzEntries() const { return List.size(); }
+    SLONG GetNumFree() const {
+        return std::count_if(List.begin(), List.end(), [](const element_type &i) { return 0 == i.second; });
+    }
+    SLONG GetNumUsed() const { return AnzEntries() - GetNumFree(); }
+
+    void ReSize(SLONG anz) {
+        for (auto i = anz; i < AnzEntries(); i++) {
+            Hash.erase(List[i].second);
+            List[i].second = 0;
+        }
+        List.resize(anz);
+        IdxBack = AnzEntries() - 1;
+    }
+
+    void ClearAlbum() {
+        for (auto &i : List) {
+            i.second = 0;
+        }
+        Hash = {};
+        IdxFront = 0;
+        IdxBack = AnzEntries() - 1;
+    }
+
+    void FillAlbum() {
+        for (auto i = 0; i < AnzEntries(); i++) {
+            if (List[i].second == 0) {
+                ULONG id = GetUniqueId();
+                List[i].second = id;
+                Hash[id] = i;
+            }
+        }
+        IdxFront = AnzEntries();
+        IdxBack = -1;
+    }
+
+    /* accessing elements */
+
+    ULONG GetIdFromIndex(SLONG i) const { return List[i].second; }
+
+    SLONG IsInAlbum(ULONG id) const {
+        if (id >= 0x1000000) {
+            return (Hash.end() != Hash.find(id));
+        }
+        if (id < AnzEntries() && (List[id].second != 0)) {
+            return 1;
+        }
+        return 0;
+    }
+
+    SLONG operator()(ULONG id) const { return find(id); }
+    SLONG find(ULONG id) const {
+        if (id >= 0x1000000) {
+            auto it = Hash.find(id);
+            if (it != Hash.end()) {
+                return it->second;
+            }
+        } else if (id < AnzEntries()) {
+            return id;
+        }
+        TeakLibW_Exception(nullptr, 0, ExcAlbumFind, Name.c_str());
+        return 0;
+    }
+
+#ifdef DEBUG_ALBUM
+    T &operator[](ULONG id) { return List.at(find(id)).first; }
+    const T &operator[](ULONG id) const { return List.at(find(id)).first; }
+#else
+    T &operator[](ULONG id) { return List[find(id)].first; }
+    const T &operator[](ULONG id) const { return List[find(id)].first; }
+#endif
+    T &at(ULONG id) { return List.at(find(id)).first; }
+    const T &at(ULONG id) const { return List.at(find(id)).first; }
+
+    /* comparison */
+
+    bool operator==(const ALBUM_V<T> &l) const { return (LastId == l.LastId) && (Name == l.Name) && (List == l.List) && (Hash == l.Hash); }
+    bool operator!=(const ALBUM_V<T> &l) const { return !operator==(l); }
+
+    bool operator==(const std::vector<T> &l) const {
+        if (AnzEntries() != l.size()) {
+            return false;
+        }
+        for (SLONG i = 0; i < AnzEntries(); ++i) {
+            if (List[i].first != l[i]) {
+                return false;
+            }
+        }
+        return true;
+    }
+    bool operator!=(const std::vector<T> &l) const { return !operator==(l); }
+
+    /* modifiers */
+
+    void ResetNextId() { LastId = 0xFFFFFF; }
+
+    ULONG push_front(ULONG id, T rhs) {
+        if (id >= 0x1000000 && (Hash.end() == Hash.find(id))) {
+            for (SLONG i = IdxFront; i < AnzEntries(); ++i) {
+                if (List[i].second == 0) {
+                    std::swap(List[i].first, rhs);
+                    List[i].second = id;
+                    Hash[id] = i;
+                    IdxFront = i + 1;
+                    return id;
+                }
+            }
+        }
+        TeakLibW_Exception(nullptr, 0, ExcAlbumInsert, Name.c_str());
+        return 0;
+    }
+
+    ULONG push_back(ULONG id, T rhs) {
+        if (id >= 0x1000000 && (Hash.end() == Hash.find(id))) {
+            for (SLONG i = IdxBack; i >= 0; --i) {
+                if (List[i].second == 0) {
+                    std::swap(List[i].first, rhs);
+                    List[i].second = id;
+                    Hash[id] = i;
+                    IdxBack = i - 1;
+                    return id;
+                }
+            }
+        }
+        TeakLibW_Exception(nullptr, 0, ExcAlbumInsert, Name.c_str());
+        return 0;
+    }
+
+    ULONG operator*=(T rhs) {
+        auto id = GetUniqueId();
+        return push_front(id, std::move(rhs));
+    }
+
+    ULONG operator+=(T rhs) {
+        auto id = GetUniqueId();
+        return push_back(id, std::move(rhs));
+    }
+
+    void operator-=(ULONG id) {
+        if (id >= 0x1000000) {
+            auto it = Hash.find(id);
+            if (it != Hash.end()) {
+                List[it->second].second = 0;
+                IdxFront = std::min(IdxFront, it->second);
+                IdxBack = std::max(IdxBack, it->second);
+            }
+            Hash.erase(id);
+            return;
+        }
+        SLONG idx = id;
+        if (idx < AnzEntries() && (List[idx].second != 0)) {
+            Hash.erase(List[idx].second);
+            List[idx].second = 0;
+            IdxFront = std::min(IdxFront, idx);
+            IdxBack = std::max(IdxBack, idx);
+            return;
+        }
+        TeakLibW_Exception(nullptr, 0, ExcAlbumDelete, Name.c_str());
+    }
+
+    SLONG GetRandomUsedIndex(TEAKRAND *random = NULL) const {
+        SLONG used = GetNumUsed();
+        if (used == 0) {
+            TeakLibW_Exception(nullptr, 0, ExcAlbumFind, Name.c_str());
+        }
+
+        SLONG target = (random != nullptr) ? random->Rand(used) : rand() % 5;
+        SLONG index = 0;
+        for (SLONG i = AnzEntries() - 1; i >= 0; --i) {
+            if (List[i].second == 0) {
+                continue;
+            }
+            if (++index > target) {
+                return List[i].second;
+            }
+        }
+        TeakLibW_Exception(nullptr, 0, ExcAlbumFind, Name.c_str());
+        return 0;
+    }
+
+    void Sort() {
+        IdxFront = 0;
+        IdxBack = AnzEntries() - 1;
+
+        auto a = List.begin();
+        auto b = List.end() - 1;
+        while (true) {
+            while ((a->second != 0) && a < b) {
+                ++a;
+            }
+            while ((b->second == 0) && a < b) {
+                --b;
+            }
+            if (a >= b) {
+                break;
+            }
+            std::iter_swap(a, b);
+        }
+#ifdef DEBUG_ALBUM
+        assert(a == b);
+#endif
+        if (a->second != 0) {
+            ++a;
+        }
+        std::stable_sort(List.begin(), a);
+        rebuild_hash_table();
+    }
+
+    void Swap(SLONG a, SLONG b) {
+        if (a == b) {
+            return;
+        }
+        IdxFront = 0;
+        IdxBack = AnzEntries() - 1;
+        if (a >= 0x1000000 && b >= 0x1000000) {
+            auto idxA = find(a);
+            auto idxB = find(b);
+            Hash.at(a) = idxB;
+            Hash.at(b) = idxA;
+            std::swap(List[idxA], List[idxB]);
+            return;
+        }
+        if (a < 0x1000000 && b < 0x1000000) {
+            auto idA = List[a].second;
+            auto idB = List[b].second;
+            if (Hash.end() != Hash.find(idA)) {
+                Hash.at(idA) = b;
+            }
+            if (Hash.end() != Hash.find(idB)) {
+                Hash.at(idB) = a;
+            }
+            std::swap(List[a], List[b]);
+            return;
+        }
+        TeakLibW_Exception(nullptr, 0, ExcAlbumInvalidArg, Name.c_str());
+    }
+
+    void check_consistent_index() {
+        for (auto i = 0; i < AnzEntries(); i++) {
+            auto id = GetIdFromIndex(i);
+            if ((id != 0) && find(id) != i) {
+                TeakLibW_Exception(nullptr, 0, ExcAlbumNotConsistent, Name.c_str());
+            }
+        }
+    }
+
+  private:
+    void rebuild_hash_table() {
+        Hash.clear();
+        for (SLONG i = 0; i < AnzEntries(); ++i) {
+            auto id = List[i].second;
+            if (id >= 0x1000000) {
+                Hash[id] = i;
+            }
+        }
+    }
+
+  private:
+    SLONG GetUniqueId() { return ++LastId; }
+
+    ULONG LastId{0xFFFFFF};
+    SLONG IdxFront{};
+    SLONG IdxBack{};
+    std::vector<element_type> List;
+    std::unordered_map<ULONG, SLONG> Hash;
+    CString Name;
+};
+
+class CRLEReader {
+  public:
+    CRLEReader(const char *path) : Ctx(nullptr), SeqLength(0), SeqUsed(0), IsSeq(false), Sequence(), IsRLE(false), Size(0), Key(0), Path(path) {
+        Ctx = fopen(path, "rb");
+        if (Ctx != nullptr) {
+            char str[6];
+            fread(str, sizeof(str), 1, Ctx);
+            if (strcmp(str, "xtRLE") == 0) {
+                IsRLE = true;
+                SLONG version = -1;
+                fread(&version, sizeof(version), 1, Ctx);
+                if (version >= 0x102) {
+                    Key = 0xA5;
+                }
+                if (version >= 0x101) {
+                    Size = -1;
+                    fread(&Size, sizeof(Size), 1, Ctx);
+                }
+            } else {
+                fseek(Ctx, 0, SEEK_END);
+                Size = static_cast<SLONG>(ftell(Ctx));
+                fseek(Ctx, 0, SEEK_SET);
+            }
+        }
+    }
+    ~CRLEReader(void) { Close(); }
+
+    bool Close(void) {
+        if (Ctx == nullptr) {
+            return false;
+        }
+        return fclose(Ctx) == 0;
+    }
+    bool Buffer(void *buffer, SLONG size) { return fread(buffer, size, 1, Ctx) > 0; }
+    bool NextSeq(void) {
+        char buf = 0;
+        if (!Buffer(&buf, 1)) {
+            return false;
+        }
+        SeqLength = buf;
+
+        if ((SeqLength & 0x80) != 0) {
+            SeqLength &= 0x7FU;
+            SeqUsed = 0;
+            IsSeq = true;
+            if (!Buffer(Sequence, SeqLength)) {
+                return false;
+            }
+            for (SLONG i = 0; i < SeqLength; i++) {
+                Sequence[i] ^= Key;
+            }
+        } else {
+            IsSeq = false;
+            if (!Buffer(Sequence, 1)) {
+                return false;
+            }
+        }
+        return true;
+    }
+    bool Read(BYTE *buffer, SLONG size, bool decode) {
+        if (!decode || !IsRLE) {
+            return Buffer(buffer, size);
+        }
+
+        for (SLONG i = 0; i < size; i++) {
+            if ((SeqLength == 0) && !NextSeq()) {
+                return false;
+            }
+
+            if (IsSeq) {
+                buffer[i] = Sequence[SeqUsed++];
+                if (SeqUsed == SeqLength) {
+                    SeqLength = 0;
+                }
+            } else {
+                buffer[i] = Sequence[0];
+                SeqLength--;
+            }
+        }
+        return true;
+    }
+
+    SLONG GetSize() { return Size; }
+
+    bool getIsRLE() { return IsRLE; }
+    void SaveAsPlainText() { }
+
+  private:
+    FILE *Ctx;
+    int8_t SeqLength;
+    int8_t SeqUsed;
+    bool IsSeq;
+    BYTE Sequence[132];
+
+    bool IsRLE;
+    SLONG Size;
+    SLONG Key;
+
+    const char *Path;
+};
+
+inline BOOL DoesFileExist(char const *path) {
+    FILE *ctx = fopen(path, "rb");
+    if (ctx != nullptr) {
+        fclose(ctx);
+        return 1;
+    }
+    return 0;
+}
+
+inline BUFFER_V<BYTE> LoadCompleteFile(char const *path) {
+    CRLEReader reader(path);
+    BUFFER_V<BYTE> buffer(reader.GetSize());
+    if (!reader.Read(buffer.getData(), buffer.AnzEntries(), true)) {
+        return buffer;
+    }
+
+    if (reader.getIsRLE()) {
+        CRLEReader konverter(path);
+        konverter.SaveAsPlainText();
+    }
+
+    return buffer;
+}
+
+#endif // COMPAT_ALBUM_H_
diff --git a/compat_global.cpp b/compat_global.cpp
new file mode 100644
index 0000000..8788ae9
--- /dev/null
+++ b/compat_global.cpp
@@ -0,0 +1,80 @@
+#include "compat_global.h"
+
+//--------------------------------------------------------------------------------------------
+// Zu erst die Ausnahmen:
+//--------------------------------------------------------------------------------------------
+const char ExcNever[] = "ExcNever";
+const char ExcCreateWindow[] = "CreateWindow failed!";
+
+//--------------------------------------------------------------------------------------------
+// Einfache globale Variablen:
+//--------------------------------------------------------------------------------------------
+const char TabSeparator[] = ";\x8";  // Zum Import der Excel-Tabellen
+
+//--------------------------------------------------------------------------------------------
+// Die Pfade der einzelnen Dateigruppen:
+//--------------------------------------------------------------------------------------------
+CString ExcelPath = ".\\%s";    // Hier sind die csv-Tabellen
+
+//--------------------------------------------------------------------------------------------
+// Die Simulationswelt mit ihren Parameter (Zeit, Spieler, Schwierigkeit, ..)
+//--------------------------------------------------------------------------------------------
+SIM Sim;
+
+//--------------------------------------------------------------------------------------------
+// Globale Daten und Tabellen:
+//--------------------------------------------------------------------------------------------
+CPlaneTypes PlaneTypes;
+CITIES Cities;
+CPlaneNames PlaneNames;
+CRouten Routen;
+BUFFER_V<CEinheit> Einheiten;
+
+//--------------------------------------------------------------------------------------------
+// Das Inventar und das schwarze Brett:
+//--------------------------------------------------------------------------------------------
+CAuftraege LastMinuteAuftraege;           // Die hängen gerade aus
+CAuftraege ReisebueroAuftraege;           // Die hängen gerade aus
+CFrachten gFrachten;                      // Die Frachtaufträge
+std::vector<CAuftraege> AuslandsAuftraege; // Aus dem Ausland
+std::vector<SLONG> AuslandsRefill;         // Aus dem Ausland
+std::vector<CFrachten> AuslandsFrachten;   // Aus dem Ausland
+std::vector<SLONG> AuslandsFRefill;        // Aus dem Ausland
+
+//--------------------------------------------------------------------------------------------
+// Globals from other AT files
+//--------------------------------------------------------------------------------------------
+
+// Öfnungszeiten:
+SLONG timeDutyOpen = 10 * 60000;
+SLONG timeDutyClose = 16 * 60000; // Nur Sa, So
+SLONG timeArabOpen = 10 * 60000;
+SLONG timeLastClose = 16 * 60000;
+SLONG timeMuseOpen = 11 * 60000;
+SLONG timeReisClose = 17 * 60000;
+SLONG timeMaklClose = 16 * 60000;
+SLONG timeWerbOpen = 12 * 60000;
+
+const RES StandardTexte{};
+
+void Init() {
+    PlaneTypes.ReInit("planetyp.csv");
+    PlaneNames.ReInit("pnames.csv");
+
+    gFrachten.Fill();
+    LastMinuteAuftraege.FillForLastMinute();
+    ReisebueroAuftraege.FillForReisebuero();
+
+    for (SLONG c = 0; c < SLONG(Cities.AnzEntries()); c++) {
+        AuslandsRefill[c] = 6;
+        AuslandsAuftraege[c].Random.SRand(Sim.Date + c + 3);
+        AuslandsAuftraege[c].FillForAusland(c);
+        AuslandsRefill[c] = 6;
+
+        AuslandsFRefill[c] = 6;
+        AuslandsFrachten[c].Random.SRand(Sim.Date + c + 3);
+        AuslandsFrachten[c].FillForAusland(c);
+        AuslandsFRefill[c] = 6;
+    }
+
+}
\ No newline at end of file
diff --git a/compat_global.h b/compat_global.h
new file mode 100644
index 0000000..b0f59ef
--- /dev/null
+++ b/compat_global.h
@@ -0,0 +1,66 @@
+#ifndef GLOBAL_H_
+#define GLOBAL_H_
+
+#include "compat.h"
+#include "defines.h"
+
+//--------------------------------------------------------------------------------------------
+// Zu erst die Ausnahmen:
+//--------------------------------------------------------------------------------------------
+extern const char ExcNever[];        // Interne Dinge; Sicherheitshalber abgefragt
+extern const char ExcCreateWindow[]; // Fenster konnte nicht erzeugt werden
+
+//--------------------------------------------------------------------------------------------
+// Einfache globale Variablen:
+//--------------------------------------------------------------------------------------------
+extern const char TabSeparator[];   // Zum Import der Excel-Tabellen
+
+//--------------------------------------------------------------------------------------------
+// Die Pfade der einzelnen Dateigruppen:
+//--------------------------------------------------------------------------------------------
+extern CString ExcelPath;    // Hier sind die csv-Tabellen
+
+//--------------------------------------------------------------------------------------------
+// Die Simulationswelt mit ihren Parameter (Zeit, Spieler, Schwierigkeit, ..)
+//--------------------------------------------------------------------------------------------
+extern SIM Sim;
+
+//--------------------------------------------------------------------------------------------
+// Globale Daten und Tabellen:
+//--------------------------------------------------------------------------------------------
+extern CPlaneTypes PlaneTypes;
+extern CITIES Cities;
+extern CPlaneNames PlaneNames;
+extern CRouten Routen;
+extern BUFFER_V<CEinheit> Einheiten;
+
+//--------------------------------------------------------------------------------------------
+// Das Inventar und die Zettel vom schwarzen Brett:
+//--------------------------------------------------------------------------------------------
+extern CAuftraege LastMinuteAuftraege;           // Die hängen gerade aus
+extern CAuftraege ReisebueroAuftraege;           // Die hängen gerade aus
+extern CFrachten gFrachten;                      // Die Frachtaufträge
+extern std::vector<CAuftraege> AuslandsAuftraege; // Aus dem Ausland
+extern std::vector<SLONG> AuslandsRefill;         // Aus dem Ausland
+extern std::vector<CFrachten> AuslandsFrachten;   // Aus dem Ausland
+extern std::vector<SLONG> AuslandsFRefill;        // Aus dem Ausland
+
+//--------------------------------------------------------------------------------------------
+// Globals from other AT files
+//--------------------------------------------------------------------------------------------
+
+// Öffnungszeiten:
+extern SLONG timeDutyOpen;
+extern SLONG timeDutyClose;
+extern SLONG timeArabOpen;
+extern SLONG timeLastClose;
+extern SLONG timeMuseOpen;
+extern SLONG timeReisClose;
+extern SLONG timeMaklClose;
+extern SLONG timeWerbOpen;
+
+extern const RES StandardTexte;
+
+void Init();
+
+#endif // GLOBAL_H_
diff --git a/compat_misc.cpp b/compat_misc.cpp
new file mode 100644
index 0000000..e53bd83
--- /dev/null
+++ b/compat_misc.cpp
@@ -0,0 +1,1191 @@
+#include "compat_misc.h"
+
+#include "compat.h"
+#include "compat_global.h"
+
+#include <cassert>
+#include <cmath>
+#include <cstdarg>
+#include <cstdint>
+#include <filesystem>
+#include <locale>
+
+//--------------------------------------------------------------------------------------------
+// Aus Debug.cpp
+//--------------------------------------------------------------------------------------------
+
+const char *ExcAssert = "Assert (called from %s:%li) failed!";
+const char *ExcGuardian = "Con/Des guardian %lx failed!";
+const char *ExcStrangeMem = "Strange new: %li bytes!";
+const char *ExcOutOfMem = "Couldn't allocate %li bytes!";
+const char *ExcNotImplemented = "Function not implemented!";
+const char *ExcImpossible = "Impossible Event %s occured";
+
+void HercPrintf(SLONG /*unused*/, const char *format, ...) {
+    va_list args;
+    va_start(args, format);
+    printf(format, args);
+    va_end(args);
+    printf("\n");
+    fflush(stdout);
+}
+
+void HercPrintf(const char *format, ...) {
+    va_list args;
+    va_start(args, format);
+    printf(format, args);
+    va_end(args);
+    printf("\n");
+    fflush(stdout);
+}
+
+void HercPrintfRed(const char *format, ...) {
+    printf("\e[1;31m");
+    va_list args;
+    va_start(args, format);
+    printf(format, args);
+    va_end(args);
+    printf("\e[m\n");
+    fflush(stdout);
+}
+
+void HercPrintfGreen(const char *format, ...) {
+    printf("\e[1;32m");
+    va_list args;
+    va_start(args, format);
+    printf(format, args);
+    va_end(args);
+    printf("\e[m\n");
+    fflush(stdout);
+}
+
+const char *ExcAlbumInsert = "Album: %s += failed!";
+const char *ExcAlbumFind = "Album: %s [] failed!";
+const char *ExcAlbumDelete = "Album: %s -= failed!";
+const char *ExcXIDUnrecoverable = "XID-Access for %li (%s) failed (unrecoverable)!";
+const char *ExcAlbumNotConsistent = "Album %s index is corrupted!";
+const char *ExcAlbumInvalidArg = "Album: %s swap() called with invalid arg!";
+
+SLONG TeakLibW_Exception(char *file, SLONG line, const char *format, ...) {
+    char buffer[128];
+    va_list args;
+    va_start(args, format);
+    vsnprintf(buffer, sizeof(buffer), format, args);
+    va_end(args);
+    HercPrintf(1, "====================================================================");
+    HercPrintf(0, "Exception in File %s, Line %li:", file, line);
+    HercPrintf(0, buffer);
+    HercPrintf(1, "====================================================================");
+    HercPrintf(0, "C++ Exception thrown. Programm will probably be terminated.");
+    throw std::runtime_error(buffer);
+}
+
+//--------------------------------------------------------------------------------------------
+// Aus Misc.cpp
+//--------------------------------------------------------------------------------------------
+
+SLONG ReadLine(BUFFER_V<UBYTE> &Buffer, SLONG BufferStart, char *Line, SLONG LineLength) {
+    SLONG c = 0;
+    SLONG d = 0;
+
+    for (c = BufferStart; c < Buffer.AnzEntries() && d < LineLength - 1; c++, d++) {
+        Line[d] = Buffer[c];
+        if (Line[d] == 13 || Line[d] == 10 || Line[d] == 26) {
+            if (c + 1 >= Buffer.AnzEntries() || (Buffer[c + 1] != 13 && Buffer[c + 1] != 10 && Buffer[c + 1] != 26)) {
+                Line[d + 1] = 0;
+                return (c + 1);
+            }
+        }
+    }
+
+    return (c);
+}
+
+__int64 StringToInt64(const CString &String) {
+    __int64 rc = 0;
+
+    for (SLONG d = 0; d < String.GetLength(); d++) {
+        rc += static_cast<__int64>(String[SLONG(d)]) << (8 * d);
+    }
+
+    return (rc);
+}
+
+CString FullFilename(const CString &Filename, const CString &PathString) {
+    CString path;
+    CString rc;
+
+    path = PathString;
+    if (std::filesystem::path::preferred_separator != '\\') {
+        std::replace(path.begin(), path.end(), static_cast<std::filesystem::path::value_type>('\\'),
+                                               std::filesystem::path::preferred_separator);
+    }
+    // assert(path[1] == ':');
+    return {bprintf(path, Filename.c_str())};
+}
+
+CString Insert1000erDots(SLONG Value) {
+    short c = 0;
+    short d = 0; // Position in neuen bzw. alten String
+    short l = 0; // Stringlänge
+    short CharsUntilPoint = 0;
+    char String[80];
+    char Tmp[80];
+
+    static char Dot = 0;
+
+    if (Dot == 0) {
+        Dot = std::use_facet<std::moneypunct<char, true>>(std::locale("")).thousands_sep();
+        if (Dot != '.' && Dot != ',' && Dot != ':' && Dot != '/' && Dot != '\'' && Dot != '`') {
+            Dot = '.';
+        }
+    }
+
+    sprintf(Tmp, "%i", Value);
+
+    l = short(strlen(Tmp));
+
+    String[0] = Tmp[0];
+    c = d = 1;
+
+    CharsUntilPoint = short((l - c) % 3);
+
+    if (Value < 0) {
+        CharsUntilPoint = short((l - 1 - c) % 3 + 1);
+    }
+
+    for (; d < l; c++, d++) {
+        if (CharsUntilPoint == 0 && d < l - 1) {
+            String[c] = Dot;
+            c++;
+            CharsUntilPoint = 3;
+        }
+
+        String[c] = Tmp[d];
+        CharsUntilPoint--;
+    }
+
+    String[c] = '\0';
+
+    return (String);
+}
+
+char *CEinheit::bString(SLONG Value) const { return (bprintf(Name, (LPCTSTR)Insert1000erDots(Value))); }
+
+//--------------------------------------------------------------------------------------------
+// Berechnet, wieviel ein Flug kostet:
+//--------------------------------------------------------------------------------------------
+SLONG CalculateFlightKerosin(SLONG VonCity, SLONG NachCity, SLONG Verbrauch, SLONG Geschwindigkeit) {
+    SLONG Kerosin = Cities.CalcDistance(VonCity, NachCity) / 1000 // weil Distanz in m übergeben wird
+                    * Verbrauch / 160                             // Liter pro Barrel
+                    / Geschwindigkeit;
+
+    return (Kerosin);
+}
+
+//--------------------------------------------------------------------------------------------
+// Berechnet, wieviel ein Flug kostet (ignoriere Kerosin-Tanks)
+//--------------------------------------------------------------------------------------------
+SLONG CalculateFlightCostNoTank(SLONG VonCity, SLONG NachCity, SLONG Verbrauch, SLONG Geschwindigkeit) {
+    SLONG Kerosin = CalculateFlightKerosin(VonCity, NachCity, Verbrauch, Geschwindigkeit);
+    SLONG Kosten = Kerosin * Sim.Kerosin;
+
+    if (Kosten < 1000) {
+        Kosten = 1000;
+    }
+
+    return (Kosten);
+}
+
+//--------------------------------------------------------------------------------------------
+// Aus Player.cpp
+//--------------------------------------------------------------------------------------------
+
+//--------------------------------------------------------------------------------------------
+// Der Spieler kauft ein Flugzeug:
+//--------------------------------------------------------------------------------------------
+ULONG PLAYER::BuyPlane(ULONG PlaneTypeId, TEAKRAND *pRnd) {
+    ULONG Id = 0;
+
+    if (Planes.GetNumFree() == 0) {
+        Planes.ReSize(Planes.AnzEntries() + 10);
+    }
+    Id = (Planes += CPlane(PlaneNames.GetUnused(pRnd), PlaneTypeId + 0x10000000, 100, 2002 + (Sim.Date / 365)));
+
+    Planes.Sort();
+
+    return Id;
+}
+
+//--------------------------------------------------------------------------------------------
+// Welche Aufträge wurden wie oft verplant?:
+//--------------------------------------------------------------------------------------------
+void PLAYER::UpdateAuftragsUsage() {
+    SLONG c = 0;
+    SLONG d = 0;
+
+    for (c = Auftraege.AnzEntries() - 1; c >= 0; c--) {
+        if (Auftraege.IsInAlbum(c) != 0) {
+            Auftraege[c].Okay = 1;
+
+            if (Auftraege[c].InPlan != -1) {
+                Auftraege[c].InPlan = 0;
+            }
+        }
+    }
+
+    for (c = 0; c < Planes.AnzEntries(); c++) {
+        if (Planes.IsInAlbum(c) != 0) {
+            CFlugplan *Plan = &Planes[c].Flugplan;
+
+            for (d = Planes[c].Flugplan.Flug.AnzEntries() - 1; d >= 0; d--) {
+                // Nur bei Aufträgen von menschlichen Spielern
+                if (Plan->Flug[d].ObjectType == 2 && (Owner == 0))
+                {
+                    // if ((PlaneTypes[Planes[c].TypeId].Passagiere>=SLONG(Auftraege[Plan->Flug[d].ObjectId].Personen) &&
+                    // Plan->Flug[d].Startdate<=Auftraege[Plan->Flug[d].ObjectId].BisDate) ||
+                    if ((Planes[c].ptPassagiere >= SLONG(Auftraege[Plan->Flug[d].ObjectId].Personen) &&
+                         Plan->Flug[d].Startdate <= Auftraege[Plan->Flug[d].ObjectId].BisDate) ||
+                        Plan->Flug[d].Startdate > Sim.Date || (Plan->Flug[d].Startdate == Sim.Date && Plan->Flug[d].Startzeit > Sim.GetHour())) {
+                        if (Auftraege[Plan->Flug[d].ObjectId].InPlan == 0) {
+                            Auftraege[Plan->Flug[d].ObjectId].InPlan = 1;
+                            Plan->Flug[d].Okay = 0; // Alles klar
+                        }
+                    }
+
+                    // if (PlaneTypes[Planes[c].TypeId].Passagiere<SLONG(Auftraege[Plan->Flug[d].ObjectId].Personen))
+                    if (Planes[c].ptPassagiere < SLONG(Auftraege[Plan->Flug[d].ObjectId].Personen)) {
+                        Auftraege[Plan->Flug[d].ObjectId].Okay = 0;
+                        Plan->Flug[d].Okay = 3; // Passagierzahl!
+                    }
+
+                    if (Plan->Flug[d].Startdate < Auftraege[Plan->Flug[d].ObjectId].Date ||
+                        Plan->Flug[d].Startdate > Auftraege[Plan->Flug[d].ObjectId].BisDate) {
+                        Auftraege[Plan->Flug[d].ObjectId].Okay = 0;
+                        Plan->Flug[d].Okay = 1; // Falscher Tag!
+                    }
+                }
+                // Frachtaufträge werden hier nicht behandelt
+                else if (Plan->Flug[d].ObjectType != 4) {
+                    Plan->Flug[d].Okay = 0; // Alles klar
+                }
+            }
+        }
+    }
+}
+
+//--------------------------------------------------------------------------------------------
+// Plant die Gate-Vergabe neu:
+//--------------------------------------------------------------------------------------------
+// Fliegt ein Flug um 15:00 (heute) ab, dann ist ein Gate von 14:00-15:59 belegt. Geht ein
+// Flug (laut Flugplan) bis 15:00, dann kommt er so gegen 14:30 an. Das Gate ist von 14:00 bis
+// 14:59 belegt
+//--------------------------------------------------------------------------------------------
+struct flug_info_t {
+    flug_info_t(CFlugplanEintrag *p, SLONG i, bool f) : flug(p), zeit(i), istAbflug(f) {}
+    CFlugplanEintrag *flug{nullptr};
+    SLONG zeit{};
+    bool istAbflug{};
+};
+
+void PLAYER::PlanGates() {
+    // Alte Gate-Einteilung löschen:
+    for (SLONG c = 0; c < 24 * 7; c++) {
+        Gates.Auslastung[c] = 0;
+    }
+
+    // Alle Flugzeuge durchgehen:
+    std::vector<flug_info_t> list;
+    for (SLONG c = 0; c < Planes.AnzEntries(); c++) {
+        if (Planes.IsInAlbum(c) == 0) {
+            continue;
+        }
+
+        CFlugplan *Plan = &Planes[c].Flugplan;
+        for (SLONG d = Planes[c].Flugplan.Flug.AnzEntries() - 1; d >= 0; d--) {
+            Planes[c].Flugplan.Flug[d].GateWarning = FALSE;
+
+            if (Plan->Flug[d].ObjectType != 1 && Plan->Flug[d].ObjectType != 2) {
+                continue;
+            }
+
+            // Ggf. Gate nehmen:
+            if (Plan->Flug[d].VonCity != static_cast<ULONG>(Sim.HomeAirportId) && Plan->Flug[d].NachCity != static_cast<ULONG>(Sim.HomeAirportId)) {
+                // Flug hat nichts mit Heimatflughafen zu tun:
+                Plan->Flug[d].Gate = -2; // Null Problemo
+                continue;
+            }
+
+            // Erst einmal mit Default-Wert initialisieren:
+            if (Plan->Flug[d].Startdate > Sim.Date || (Plan->Flug[d].Startdate == Sim.Date && Plan->Flug[d].Startzeit > Sim.GetHour() + 1)) {
+                Plan->Flug[d].Gate = -1; // Kein Gate frei
+            }
+
+            SLONG tmp = 0;
+            if (Plan->Flug[d].VonCity == static_cast<ULONG>(Sim.HomeAirportId)) {
+                tmp = Plan->Flug[d].Startzeit + (Plan->Flug[d].Startdate - Sim.Date) * 24;
+            } else {
+                tmp = Plan->Flug[d].Landezeit - 1 + (Plan->Flug[d].Landedate - Sim.Date) * 24;
+            }
+
+            if (tmp <= 1 || tmp >= 24 * 7 - 1) {
+                continue;
+            }
+
+            // Abflug oder Ankunft?
+            if (Plan->Flug[d].VonCity == ULONG(Sim.HomeAirportId)) {
+                list.emplace_back(&Plan->Flug[d], tmp - 1, true);
+            } else // Ankunft!
+            {
+                list.emplace_back(&Plan->Flug[d], tmp, false);
+            }
+        }
+    }
+    std::sort(list.begin(), list.end(), [](const flug_info_t &a, const flug_info_t &b) { return a.zeit < b.zeit; });
+
+    std::vector<std::vector<bool>> auslastungProGate;
+    auslastungProGate.resize(Gates.NumRented);
+    for (auto &i : auslastungProGate) {
+        i.resize(24 * 7, false);
+    }
+
+    for (auto &i : list) {
+        bool found = false;
+        for (SLONG n = 0; n < Gates.NumRented && !found; n++) {
+            if (auslastungProGate[n][i.zeit] || (auslastungProGate[n][i.zeit + 1] && i.istAbflug)) {
+                continue;
+            }
+
+            // Gate wird für Flug veranschlagt:
+            i.flug->Gate = Gates.Gates[n].Nummer;
+
+            auslastungProGate[n][i.zeit] = true;
+            ++Gates.Auslastung[i.zeit];
+
+            if (i.istAbflug) {
+                auslastungProGate[n][i.zeit + 1] = true;
+                ++Gates.Auslastung[i.zeit + 1];
+            }
+
+            found = true;
+        }
+
+        if (!found) {
+            // Kein Gate mehr frei:
+            i.flug->Gate = -1;
+
+            Gates.Auslastung[i.zeit] = static_cast<UBYTE>(Gates.NumRented + 1);
+
+            if (i.istAbflug) {
+                Gates.Auslastung[i.zeit + 1] = static_cast<UBYTE>(Gates.NumRented + 1);
+            }
+
+            // Andere Flüge warnen:
+            if (Owner != 0) {
+                continue;
+            }
+            for (SLONG e = 0; e < Planes.AnzEntries(); e++) {
+                if (Planes.IsInAlbum(e) == 0) {
+                    continue;
+                }
+
+                CFlugplan &qPlan = Planes[e].Flugplan;
+                for (SLONG f = qPlan.Flug.AnzEntries() - 1; f >= 0; f--) {
+                    CFlugplanEintrag &qEintrag = qPlan.Flug[f];
+                    if (qEintrag.ObjectType != 1 && qEintrag.ObjectType != 2) {
+                        continue;
+                    }
+                    SLONG tmp = i.zeit;
+                    if (i.istAbflug) {
+                        if (qEintrag.VonCity == ULONG(Sim.HomeAirportId) && abs(qEintrag.Startzeit + (qEintrag.Startdate - Sim.Date) * 24 - tmp) < 2) {
+                            qEintrag.GateWarning = TRUE;
+                        } else if (qEintrag.NachCity == ULONG(Sim.HomeAirportId) && (qEintrag.Landezeit + (qEintrag.Landedate - Sim.Date) * 24 == tmp ||
+                                                                                     qEintrag.Landezeit + (qEintrag.Landedate - Sim.Date) * 24 == tmp + 1)) {
+                            qEintrag.GateWarning = TRUE;
+                        }
+                    } else {
+                        if (qEintrag.VonCity == ULONG(Sim.HomeAirportId) && (qEintrag.Startzeit + (qEintrag.Startdate - Sim.Date) * 24 == tmp ||
+                                                                             qEintrag.Startzeit + (qEintrag.Startdate - Sim.Date) * 24 == tmp + 1)) {
+                            qEintrag.GateWarning = TRUE;
+                        } else if (qEintrag.NachCity == ULONG(Sim.HomeAirportId) && qEintrag.Landezeit - 1 + (qEintrag.Landedate - Sim.Date) * 24 == tmp) {
+                            qEintrag.GateWarning = TRUE;
+                        }
+                    }
+                }
+            }
+        }
+    }
+}
+
+//--------------------------------------------------------------------------------------------
+// Welche Frachtaufträge wurden wie oft verplant?:
+//--------------------------------------------------------------------------------------------
+void PLAYER::UpdateFrachtauftragsUsage() {
+    SLONG c = 0;
+    SLONG d = 0;
+
+    // Nur bei Aufträgen von menschlichen Spielern
+    if (Owner == 1) {
+        return;
+    }
+
+    // TonsOpen bei allen Frachtaufträge resetten:
+    for (c = Frachten.AnzEntries() - 1; c >= 0; c--) {
+        if (Frachten.IsInAlbum(c) != 0) {
+            Frachten[c].Okay = 1;
+
+            if (Frachten[c].InPlan != -1 && Frachten[c].TonsLeft > 0) {
+                Frachten[c].InPlan = 0;
+                Frachten[c].TonsOpen = Frachten[c].TonsLeft;
+            }
+        }
+    }
+
+    // TonsOpen bei allen Frachtaufträge neu berechnen:
+    for (c = 0; c < Planes.AnzEntries(); c++) {
+        if (Planes.IsInAlbum(c) != 0) {
+            CFlugplan *Plan = &Planes[c].Flugplan;
+
+            for (d = 0; d < Planes[c].Flugplan.Flug.AnzEntries(); d++) {
+                CFlugplanEintrag &qFPE = Plan->Flug[d];
+
+                if (qFPE.ObjectType == 4) {
+                    if (qFPE.Startdate < Frachten[qFPE.ObjectId].Date || qFPE.Startdate > Frachten[qFPE.ObjectId].BisDate) {
+                        Frachten[qFPE.ObjectId].Okay = 0;
+                        Frachten[qFPE.ObjectId].InPlan = 1; // New
+                        qFPE.Okay = 1;                      // Falscher Tag!
+                    } else if (qFPE.Startdate <= Frachten[qFPE.ObjectId].BisDate || qFPE.Startdate > Sim.Date ||
+                               (qFPE.Startdate == Sim.Date && qFPE.Startzeit > Sim.GetHour())) {
+                        CFracht &qFracht = Frachten[qFPE.ObjectId];
+
+                        // Ist dieser Frachtflug überhaupt noch zu erledigen?
+                        if (qFracht.TonsLeft != 0) {
+                            // Wir misbrauchen bei Frachtflügen das Passagierfeld um zu speichern, wieviel Fracht hier mitfliegt
+                            qFPE.Passagiere = Planes[c].ptPassagiere / 10;
+
+                            // Flug nur beachten, wenn er noch nicht gestartet ist:
+                            // Heute ist Tag 5 15:00
+                            // Flug ging an Tag 4 16:00 los. Tag < 5
+                            // Flug 2 geht an Tag 5 18:00 los
+
+                            BOOL ignoreFlight = 0;
+                            if (qFPE.Startdate < Sim.Date) {
+                                ignoreFlight = 1;
+                            } // (qFPE.Startzeit==Sim.GetHour() && (Sim.GetHour()<30 || Planes[c].Ort!=-5)))
+                            if (qFPE.Startdate == Sim.Date && qFPE.Startzeit < Sim.GetHour()) {
+                                ignoreFlight = 1;
+                            }
+
+                            if (!static_cast<bool>(ignoreFlight)) {
+                                qFracht.TonsOpen -= Planes[c].ptPassagiere / 10;
+                            }
+
+                            if (qFracht.TonsOpen <= 0) {
+                                qFPE.Passagiere -= UWORD(-qFracht.TonsOpen);
+
+                                qFracht.TonsOpen = 0;
+                                qFracht.InPlan = 1;
+                                qFPE.Okay = 0; // Alles klar
+                            }
+
+                            // Bei Frachten warnen, wenn die Frachtmenge auf 0 schrumpft:
+                            if (qFPE.Passagiere == 0) {
+                                qFPE.GateWarning = TRUE;
+                            }
+                        }
+                    }
+                }
+            }
+        }
+    }
+}
+
+//--------------------------------------------------------------------------------------------
+// Schaut nach, ob der Flugzeugname schon verwendet wird:
+//--------------------------------------------------------------------------------------------
+BOOL PLAYERS::IsPlaneNameInUse(const CString &PlaneName) {
+    SLONG c = 0;
+
+    for (c = 0; c < AnzPlayers; c++) {
+        if (Players[c].Planes.IsPlaneNameInUse(PlaneName) != 0) {
+            return (TRUE);
+        }
+    }
+
+    return (FALSE);
+}
+
+//--------------------------------------------------------------------------------------------
+// Aus Planetyp.cpp
+//--------------------------------------------------------------------------------------------
+CPlaneTypes::CPlaneTypes(const CString &TabFilename) : ALBUM_V<CPlaneType>("PlaneTypes") { ReInit(TabFilename); }
+
+void CPlaneTypes::ReInit(const CString &TabFilename) {
+    // CStdioFile    Tab;
+    BUFFER_V<char> Line(800);
+    SLONG Id = 0;
+
+    // Load Table header:
+    auto FileData = LoadCompleteFile(FullFilename(TabFilename, ExcelPath));
+    SLONG FileP = 0;
+
+    // Die erste Zeile einlesen
+    FileP = ReadLine(FileData, FileP, Line.getData(), 800);
+
+    PlaneTypes.ReSize(MAX_PLANETYPES);
+
+    while (true) {
+        if (FileP >= FileData.AnzEntries()) {
+            break;
+        }
+        FileP = ReadLine(FileData, FileP, Line.getData(), 800);
+
+        // if (!Tab.ReadString (Line.getData(), 800)) break;
+        TeakStrRemoveEndingCodes(Line.getData(), "\xd\xa\x1a\r");
+
+        // Tabellenzeile hinzufügen:
+        Id = atol(strtok(Line.getData(), ";\x8\"")) + 0x10000000;
+
+        // Hinzufügen (darf noch nicht existieren):
+        if (IsInAlbum(Id) != 0) {
+            TeakLibW_Exception(FNL, ExcNever);
+        }
+
+        CPlaneType planeType;
+        planeType.Hersteller = strtok(nullptr, TabSeparator);
+        planeType.Name = strtok(nullptr, TabSeparator);
+        planeType.NotizblockPhoto = StringToInt64(strtok(nullptr, TabSeparator));
+        planeType.AnzPhotos = atoi(strtok(nullptr, TabSeparator));
+        planeType.FirstMissions = atoi(strtok(nullptr, TabSeparator));
+        planeType.FirstDay = atoi(strtok(nullptr, TabSeparator));
+        planeType.Erstbaujahr = atoi(strtok(nullptr, TabSeparator));
+        planeType.Spannweite = atoi(strtok(nullptr, TabSeparator));
+        planeType.Laenge = atoi(strtok(nullptr, TabSeparator));
+        planeType.Hoehe = atoi(strtok(nullptr, TabSeparator));
+        planeType.Startgewicht = atoi(strtok(nullptr, TabSeparator));
+        planeType.Passagiere = atoi(strtok(nullptr, TabSeparator));
+        planeType.Geschwindigkeit = atoi(strtok(nullptr, TabSeparator));
+        planeType.Reichweite = atoi(strtok(nullptr, TabSeparator));
+        planeType.Triebwerke = strtok(nullptr, TabSeparator);
+        planeType.Schub = atoi(strtok(nullptr, TabSeparator));
+        planeType.AnzPiloten = atoi(strtok(nullptr, TabSeparator));
+        planeType.AnzBegleiter = atoi(strtok(nullptr, TabSeparator));
+        planeType.Tankgroesse = atoi(strtok(nullptr, TabSeparator));
+        planeType.Verbrauch = atoi(strtok(nullptr, TabSeparator));
+        planeType.Preis = atoi(strtok(nullptr, TabSeparator));
+        planeType.Wartungsfaktor = FLOAT(atof(strtok(nullptr, TabSeparator)));
+        planeType.Kommentar = strtok(nullptr, TabSeparator);
+
+        push_back(Id, std::move(planeType));
+    }
+}
+
+CPlane::CPlane(const CString &Name, ULONG TypeId, UBYTE Zustand, SLONG Baujahr) {
+    CPlane::Name = Name;
+    CPlane::TypeId = TypeId;
+
+    if (TypeId != -1) {
+        CPlaneType &qPlaneType = PlaneTypes[TypeId];
+        ptReichweite = qPlaneType.Reichweite;
+        ptGeschwindigkeit = qPlaneType.Geschwindigkeit;
+        ptPassagiere = qPlaneType.Passagiere;
+        ptVerbrauch = qPlaneType.Verbrauch;
+    }
+
+    CPlane::Flugplan.StartCity = CPlane::Ort;
+}
+
+//--------------------------------------------------------------------------------------------
+// Überprüft, die Flugpläne für ein Flugzeug und streicht ggf. Flüge
+//--------------------------------------------------------------------------------------------
+void CPlane::CheckFlugplaene(SLONG PlayerNum, BOOL Sort, BOOL PlanGates) {
+    SLONG c = 0;
+    SLONG d = 0;
+
+    // Zeitlich sortieren:
+    for (c = Flugplan.Flug.AnzEntries() - 1; c > 0; c--) {
+        if ((Flugplan.Flug[c - 1].ObjectType == 0 && Flugplan.Flug[c].ObjectType != 0) ||
+            ((Sort != 0) && Flugplan.Flug[c - 1].ObjectType != 0 && Flugplan.Flug[c].ObjectType != 0 &&
+             Flugplan.Flug[c - 1].Startdate > Flugplan.Flug[c].Startdate) ||
+            ((Sort != 0) && Flugplan.Flug[c - 1].ObjectType != 0 && Flugplan.Flug[c].ObjectType != 0 &&
+             Flugplan.Flug[c - 1].Startdate == Flugplan.Flug[c].Startdate && Flugplan.Flug[c - 1].Startzeit > Flugplan.Flug[c].Startzeit)) {
+            CFlugplanEintrag tmpFPE;
+
+            tmpFPE = Flugplan.Flug[c - 1];
+            Flugplan.Flug[c - 1] = Flugplan.Flug[c];
+            Flugplan.Flug[c] = tmpFPE;
+
+#ifdef DEMO
+            if (Flugplan.Flug[c - 1].Startdate > 109) {
+                Flugplan.Flug[c - 1].ObjectId++;
+            }
+#endif
+
+            c += 2;
+            if (c > Flugplan.Flug.AnzEntries()) {
+                c = Flugplan.Flug.AnzEntries();
+            }
+        }
+    }
+
+    // Automatikflüge löschen, andere ergänzen:
+    for (c = Flugplan.Flug.AnzEntries() - 1; c >= 0; c--) {
+        if (Flugplan.Flug[c].Startdate > Sim.Date || (Flugplan.Flug[c].Startdate == Sim.Date && Flugplan.Flug[c].Startzeit > Sim.GetHour() + 1)) {
+            if (Flugplan.Flug[c].ObjectType == 3) {
+                Flugplan.Flug[c].ObjectType = 0;
+            } else if (Flugplan.Flug[c].ObjectType != 0) {
+                if (Flugplan.Flug[c].ObjectType == 1) // Typ: Route
+                {
+                    Flugplan.Flug[c].VonCity = Routen[Flugplan.Flug[c].ObjectId].VonCity;
+                    Flugplan.Flug[c].NachCity = Routen[Flugplan.Flug[c].ObjectId].NachCity;
+                } else if (Flugplan.Flug[c].ObjectType == 2) // Typ: Auftrag
+                {
+                    Flugplan.Flug[c].VonCity = Sim.Players.Players[PlayerNum].Auftraege[Flugplan.Flug[c].ObjectId].VonCity;
+                    Flugplan.Flug[c].NachCity = Sim.Players.Players[PlayerNum].Auftraege[Flugplan.Flug[c].ObjectId].NachCity;
+                } else if (Flugplan.Flug[c].ObjectType == 4) // Typ: Fracht
+                {
+                    Flugplan.Flug[c].VonCity = Sim.Players.Players[PlayerNum].Frachten[Flugplan.Flug[c].ObjectId].VonCity;
+                    Flugplan.Flug[c].NachCity = Sim.Players.Players[PlayerNum].Frachten[Flugplan.Flug[c].ObjectId].NachCity;
+                }
+
+                // SLONG Dauer = Cities.CalcFlugdauer (Flugplan.Flug[c].VonCity, Flugplan.Flug[c].NachCity, PlaneTypes[TypeId].Geschwindigkeit);
+                SLONG Dauer = Cities.CalcFlugdauer(Flugplan.Flug[c].VonCity, Flugplan.Flug[c].NachCity, ptGeschwindigkeit);
+                Flugplan.Flug[c].Landezeit = (Flugplan.Flug[c].Startzeit + Dauer) % 24;
+
+                Flugplan.Flug[c].Landedate = Flugplan.Flug[c].Startdate;
+                if (Flugplan.Flug[c].Landezeit < Flugplan.Flug[c].Startzeit) {
+                    Flugplan.Flug[c].Landedate++;
+                }
+
+                if (Dauer >= 24) {
+                    Flugplan.Flug[c].ObjectType = 0;
+                    redprintf("Flight takes too long!");
+                }
+            }
+        }
+    }
+
+    // Zeitlich sortieren:
+    for (c = Flugplan.Flug.AnzEntries() - 1; c > 0; c--) {
+        if ((Flugplan.Flug[c - 1].ObjectType == 0 && Flugplan.Flug[c].ObjectType != 0) ||
+            ((Sort != 0) && Flugplan.Flug[c - 1].ObjectType != 0 && Flugplan.Flug[c].ObjectType != 0 &&
+             Flugplan.Flug[c - 1].Startdate > Flugplan.Flug[c].Startdate) ||
+            ((Sort != 0) && Flugplan.Flug[c - 1].ObjectType != 0 && Flugplan.Flug[c].ObjectType != 0 &&
+             Flugplan.Flug[c - 1].Startdate == Flugplan.Flug[c].Startdate && Flugplan.Flug[c - 1].Startzeit > Flugplan.Flug[c].Startzeit)) {
+            CFlugplanEintrag tmpFPE;
+
+            tmpFPE = Flugplan.Flug[c - 1];
+            Flugplan.Flug[c - 1] = Flugplan.Flug[c];
+            Flugplan.Flug[c] = tmpFPE;
+
+#ifdef DEMO
+            if (Flugplan.Flug[c - 1].Startdate > 39) {
+                Flugplan.Flug[c - 1].NachCity++;
+            }
+#endif
+
+            c += 2;
+            if (c > Flugplan.Flug.AnzEntries()) {
+                c = Flugplan.Flug.AnzEntries();
+            }
+        }
+    }
+
+    // Nötigenfalls am Anfang automatische Flüge einbauen:
+    if (Flugplan.Flug[0].ObjectType != 0 && Cities(Flugplan.Flug[0].VonCity) != static_cast<ULONG>(Cities(Flugplan.StartCity))) {
+        // Automatik-Flug einfügen:
+        for (d = Flugplan.Flug.AnzEntries() - 1; d > 0; d--) {
+            Flugplan.Flug[d] = Flugplan.Flug[d - 1];
+        }
+
+        Flugplan.Flug[0].ObjectType = 3;
+        Flugplan.Flug[0].VonCity = Flugplan.StartCity;
+        Flugplan.Flug[0].NachCity = Flugplan.Flug[1].VonCity;
+        Flugplan.Flug[0].Startdate = Sim.Date;
+        Flugplan.Flug[0].Startzeit = Sim.GetHour() + 2;
+
+        // SLONG Dauer = Cities.CalcFlugdauer (Flugplan.Flug[0].VonCity, Flugplan.Flug[0].NachCity, PlaneTypes[TypeId].Geschwindigkeit);
+        SLONG Dauer = Cities.CalcFlugdauer(Flugplan.Flug[0].VonCity, Flugplan.Flug[0].NachCity, ptGeschwindigkeit);
+        Flugplan.Flug[0].Landezeit = (Flugplan.Flug[0].Startzeit + Dauer) % 24;
+        Flugplan.Flug[0].Landedate = Flugplan.Flug[0].Startdate + (Flugplan.Flug[0].Startzeit + Dauer) / 24;
+    }
+
+    // Nötigenfalls zwischendurch automatische Flüge einbauen:
+    for (c = 0; c < Flugplan.Flug.AnzEntries() - 1; c++) {
+        if (Flugplan.Flug[c + 1].ObjectType == 0) {
+            break;
+        }
+
+        SLONG VonCity = Flugplan.Flug[c + 1].VonCity;
+        SLONG NachCity = Flugplan.Flug[c].NachCity;
+
+        if (VonCity > 0x01000000) {
+            VonCity = Cities(VonCity);
+        }
+        if (NachCity > 0x01000000) {
+            NachCity = Cities(NachCity);
+        }
+
+        if (VonCity != NachCity) {
+            // Automatik-Flug einfügen:
+            for (d = Flugplan.Flug.AnzEntries() - 1; d > c + 1; d--) {
+                Flugplan.Flug[d] = Flugplan.Flug[d - 1];
+            }
+
+            Flugplan.Flug[c + 1].ObjectType = 3;
+            Flugplan.Flug[c + 1].VonCity = Flugplan.Flug[c + 0].NachCity;
+            Flugplan.Flug[c + 1].NachCity = Flugplan.Flug[c + 2].VonCity;
+            Flugplan.Flug[c + 1].Startzeit = Flugplan.Flug[c + 0].Landezeit;
+            Flugplan.Flug[c + 1].Startdate = Flugplan.Flug[c + 0].Landedate;
+
+            // Prüfen, ob Startzeit- und Datum auch in der Zukunft liegen:
+            if (Flugplan.Flug[c + 1].Startdate < Sim.Date) {
+                Flugplan.Flug[c + 1].Startdate = Sim.Date;
+            }
+            if (Flugplan.Flug[c + 1].Startdate == Sim.Date && Flugplan.Flug[c + 1].Startzeit <= Sim.GetHour() + 1) {
+                Flugplan.Flug[c + 1].Startzeit = Sim.GetHour() + 2;
+            }
+
+            // SLONG Dauer = Cities.CalcFlugdauer (Flugplan.Flug[c+1].VonCity, Flugplan.Flug[c+1].NachCity, PlaneTypes[TypeId].Geschwindigkeit);
+            SLONG Dauer = Cities.CalcFlugdauer(Flugplan.Flug[c + 1].VonCity, Flugplan.Flug[c + 1].NachCity, ptGeschwindigkeit);
+            Flugplan.Flug[c + 1].Landezeit = (Flugplan.Flug[c + 1].Startzeit + Dauer) % 24;
+            Flugplan.Flug[c + 1].Landedate = Flugplan.Flug[c + 1].Startdate + (Flugplan.Flug[c + 1].Startzeit + Dauer) / 24;
+        }
+    }
+
+    // Ggf. verschieben, damit die Zeiten passen:
+    for (c = 0; c < Flugplan.Flug.AnzEntries() - 1; c++) {
+        if (Flugplan.Flug[c + 1].ObjectType == 0) {
+            break;
+        }
+
+        SLONG tTime = (Flugplan.Flug[c].Landezeit + 1) % 24;
+        SLONG tDate = Flugplan.Flug[c].Landedate + (Flugplan.Flug[c].Landezeit + 1) / 24;
+
+        if (Flugplan.Flug[c + 1].Startdate < tDate) {
+            Flugplan.Flug[c + 1].Startdate = tDate;
+            Flugplan.Flug[c + 1].Startzeit = tTime;
+
+            // SLONG Dauer = Cities.CalcFlugdauer (Flugplan.Flug[c+1].VonCity, Flugplan.Flug[c+1].NachCity, PlaneTypes[TypeId].Geschwindigkeit);
+            SLONG Dauer = Cities.CalcFlugdauer(Flugplan.Flug[c + 1].VonCity, Flugplan.Flug[c + 1].NachCity, ptGeschwindigkeit);
+            Flugplan.Flug[c + 1].Landezeit = (Flugplan.Flug[c + 1].Startzeit + Dauer) % 24;
+            Flugplan.Flug[c + 1].Landedate = Flugplan.Flug[c + 1].Startdate + (Flugplan.Flug[c + 1].Startzeit + Dauer) / 24;
+        } else if (Flugplan.Flug[c + 1].Startdate == tDate && Flugplan.Flug[c + 1].Startzeit < tTime) {
+            Flugplan.Flug[c + 1].Startzeit = tTime;
+
+            // SLONG Dauer = Cities.CalcFlugdauer (Flugplan.Flug[c+1].VonCity, Flugplan.Flug[c+1].NachCity, PlaneTypes[TypeId].Geschwindigkeit);
+            SLONG Dauer = Cities.CalcFlugdauer(Flugplan.Flug[c + 1].VonCity, Flugplan.Flug[c + 1].NachCity, ptGeschwindigkeit);
+            Flugplan.Flug[c + 1].Landezeit = (Flugplan.Flug[c + 1].Startzeit + Dauer) % 24;
+            Flugplan.Flug[c + 1].Landedate = Flugplan.Flug[c + 1].Startdate + (Flugplan.Flug[c + 1].Startzeit + Dauer) / 24;
+        }
+    }
+
+    // Überschüssige Flüge abschneiden:
+    for (c = 0; c < Flugplan.Flug.AnzEntries(); c++) {
+        if (Flugplan.Flug[c].ObjectType == 0) {
+            break;
+        }
+
+        if (Flugplan.Flug[c].Startdate >= Sim.Date + 7) {
+            Flugplan.Flug[c].ObjectType = 0;
+            if (c > 0 && Flugplan.Flug[c - 1].ObjectType == 3) {
+                Flugplan.Flug[c - 1].ObjectType = 0;
+            }
+        }
+    }
+
+    // Automatik-Flüge möglichst spät ansetzen:
+    for (c = 0; c < Flugplan.Flug.AnzEntries() - 1; c++) {
+        if (Flugplan.Flug[c + 1].ObjectType == 0) {
+            break;
+        }
+
+        if (Flugplan.Flug[c].ObjectType == 3 &&
+            (Flugplan.Flug[c].Startdate > Sim.Date || (Flugplan.Flug[c].Startdate == Sim.Date && Flugplan.Flug[c].Startzeit > Sim.GetHour() + 1))) {
+            SLONG tTime = (Flugplan.Flug[c + 1].Startzeit - 1 + 24) % 24;
+            SLONG tDate = Flugplan.Flug[c + 1].Startdate - static_cast<SLONG>(Flugplan.Flug[c + 1].Startzeit == 0);
+
+            if (Flugplan.Flug[c].Landedate < tDate) {
+                Flugplan.Flug[c].Landedate = tDate;
+                Flugplan.Flug[c].Landezeit = tTime;
+
+                // SLONG Dauer = Cities.CalcFlugdauer (Flugplan.Flug[c].VonCity, Flugplan.Flug[c].NachCity, PlaneTypes[TypeId].Geschwindigkeit);
+                SLONG Dauer = Cities.CalcFlugdauer(Flugplan.Flug[c].VonCity, Flugplan.Flug[c].NachCity, ptGeschwindigkeit);
+                Flugplan.Flug[c].Startzeit = (Flugplan.Flug[c].Landezeit - Dauer + 480) % 24;
+                Flugplan.Flug[c].Startdate = Flugplan.Flug[c].Landedate + (Flugplan.Flug[c].Landezeit - Dauer - 23) / 24;
+            } else if (Flugplan.Flug[c].Landedate == tDate && Flugplan.Flug[c].Landezeit < tTime) {
+                Flugplan.Flug[c].Landezeit = tTime;
+
+                // SLONG Dauer = Cities.CalcFlugdauer (Flugplan.Flug[c].VonCity, Flugplan.Flug[c].NachCity, PlaneTypes[TypeId].Geschwindigkeit);
+                SLONG Dauer = Cities.CalcFlugdauer(Flugplan.Flug[c].VonCity, Flugplan.Flug[c].NachCity, ptGeschwindigkeit);
+                Flugplan.Flug[c].Startzeit = (Flugplan.Flug[c].Landezeit - Dauer + 480) % 24;
+                Flugplan.Flug[c].Startdate = Flugplan.Flug[c].Landedate + (Flugplan.Flug[c].Landezeit - Dauer - 23) / 24;
+            }
+        }
+    }
+
+    if (PlanGates != 0) {
+        Sim.Players.Players[PlayerNum].PlanGates();
+    }
+}
+
+BOOL CPlanes::IsPlaneNameInUse(const CString &PlaneName) {
+    SLONG c = 0;
+
+    for (c = 0; c < AnzEntries(); c++) {
+        if ((IsInAlbum(c) != 0) && at(c).Name == PlaneName) {
+            return (TRUE);
+        }
+    }
+
+    return (FALSE);
+}
+
+CPlaneNames::CPlaneNames(const CString &TabFilename) { ReInit(TabFilename); }
+
+void CPlaneNames::ReInit(const CString &TabFilename) {
+    // CStdioFile    Tab;
+    CString str;
+    BUFFER_V<char> Line(300);
+    SLONG Anz1 = 0;
+    SLONG Anz2 = 0;
+
+    // Load Table header:
+    auto FileData = LoadCompleteFile(FullFilename(TabFilename, ExcelPath));
+    SLONG FileP = 0;
+
+    // Die erste Zeile einlesen
+    FileP = ReadLine(FileData, FileP, Line.getData(), 300);
+
+    NameBuffer1.ReSize(MAX_PNAMES1);
+    NameBuffer2.ReSize(MAX_PNAMES1);
+
+    while (true) {
+        if (FileP >= FileData.AnzEntries()) {
+            break;
+        }
+        FileP = ReadLine(FileData, FileP, Line.getData(), 300);
+
+        TeakStrRemoveEndingCodes(Line.getData(), "\xd\xa\x1a\r");
+
+        // Tabellenzeile hinzufügen:
+        str = strtok(Line.getData(), ";\x8\"");
+
+        if (atoi(strtok(nullptr, TabSeparator)) == 1) {
+            if (Anz1 >= MAX_PNAMES1) {
+                TeakLibW_Exception(FNL, ExcImpossible, "");
+            }
+            NameBuffer1[Anz1++] = str;
+        } else {
+            if (Anz2 >= MAX_PNAMES2) {
+                TeakLibW_Exception(FNL, ExcImpossible, "");
+            }
+            NameBuffer2[Anz2++] = str;
+        }
+    }
+
+    // Keine freien Plätze offen lassen:
+    NameBuffer1.ReSize(Anz1);
+    NameBuffer2.ReSize(Anz2);
+}
+
+CString CPlaneNames::GetRandom(TEAKRAND *pRnd) {
+    if (pRnd != nullptr) {
+        return (NameBuffer1[1 + pRnd->Rand((NameBuffer1.AnzEntries() - 1))]);
+    }
+    return (NameBuffer1[1 + rand() % (NameBuffer1.AnzEntries() - 1)]);
+}
+
+CString CPlaneNames::GetUnused(TEAKRAND *pRnd) {
+    SLONG c = 0;
+    CString Name;
+
+    // Namen erster Qualitätsstufe
+    for (c = 0; c < NameBuffer1.AnzEntries(); c++) {
+        Name = GetRandom(pRnd);
+        if (Sim.Players.IsPlaneNameInUse(Name) == 0) {
+            return (Name);
+        }
+    }
+
+    for (c = 1; c < NameBuffer1.AnzEntries(); c++) {
+        if (Sim.Players.IsPlaneNameInUse(NameBuffer1[c]) == 0) {
+            return (NameBuffer1[c]);
+        }
+    }
+
+    // Namen zweiter Qualitätsstufe
+    for (c = 0; c < NameBuffer2.AnzEntries(); c++) {
+        if (pRnd != nullptr) {
+            Name = NameBuffer2[1 + pRnd->Rand((NameBuffer2.AnzEntries() - 1))];
+        } else {
+            Name = NameBuffer2[1 + rand() % (NameBuffer2.AnzEntries() - 1)];
+        }
+
+        if (Sim.Players.IsPlaneNameInUse(Name) == 0) {
+            return (Name);
+        }
+    }
+
+    for (c = 1; c < NameBuffer2.AnzEntries(); c++) {
+        if (Sim.Players.IsPlaneNameInUse(NameBuffer2[c]) == 0) {
+            return (NameBuffer2[c]);
+        }
+    }
+
+    return ("ohne Name");
+}
+
+//--------------------------------------------------------------------------------------------
+// Aus Schedule.cpp
+//--------------------------------------------------------------------------------------------
+
+void CFlugplan::UpdateNextFlight() {
+    NextFlight = -1;
+    for (SLONG e = 0; e < Flug.AnzEntries(); e++) {
+        if (NextFlight == -1 && (Flug[e].ObjectType != 0) &&
+            (Flug[e].Landedate > Sim.Date || (Flug[e].Landedate == Sim.Date && Flug[e].Landezeit >= Sim.GetHour()))) {
+            NextFlight = e;
+        }
+    }
+}
+
+void CFlugplan::UpdateNextStart() {
+    NextStart = -1;
+    for (SLONG e = 0; e < Flug.AnzEntries(); e++) {
+        if ((Flug[e].ObjectType != 0) && (Flug[e].Startdate > Sim.Date || (Flug[e].Startdate == Sim.Date && Flug[e].Startzeit + 1 >= Sim.GetHour()))) {
+            NextStart = e;
+            break;
+        }
+    }
+}
+//--------------------------------------------------------------------------------------------
+// Berechnet die Zahl der Passagiere auf dem Flug, wenn der Flug in diesem Augenblick erstellt/
+// geändert wird. Kurzfristige Flüge haben weniger passagiere
+//--------------------------------------------------------------------------------------------
+void CFlugplanEintrag::CalcPassengers(SLONG PlayerNum, CPlane &qPlane) {
+    PLAYER &qPlayer = Sim.Players.Players[PlayerNum];
+
+    // Routen automatisch ergänzen:
+    if (ObjectType == 1) {
+        VonCity = Routen[ObjectId].VonCity;
+        NachCity = Routen[ObjectId].NachCity;
+
+        SLONG Dauer = Cities.CalcFlugdauer(VonCity, NachCity, qPlane.ptGeschwindigkeit);
+        Landezeit = (Startzeit + Dauer) % 24;
+        Landedate = Startdate;
+        if (Landezeit < Startzeit) {
+            Landedate++;
+        }
+    }
+
+    if (ObjectType == 2) {
+        // Auftrag:
+        Passagiere = static_cast<UWORD>(min(qPlane.MaxPassagiere, SLONG(qPlayer.Auftraege[ObjectId].Personen)));
+
+        PassagiereFC = static_cast<UWORD>(qPlayer.Auftraege[ObjectId].Personen - Passagiere);
+    }
+}
+
+void CFlugplanEintrag::FlightChanged() { HoursBefore = UBYTE((Startdate - Sim.Date) * 24 + (Startzeit - Sim.GetHour())); }
+
+SLONG CFlugplanEintrag::GetEinnahmen(SLONG PlayerNum, const CPlane &qPlane) const {
+    switch (ObjectType) {
+    // Route:
+    case 1:
+        return (Ticketpreis * Passagiere + TicketpreisFC * PassagiereFC);
+        break;
+
+        // Auftrag:
+    case 2:
+        return (Sim.Players.Players[PlayerNum].Auftraege[ObjectId].Praemie);
+        break;
+
+        // Leerflug:
+    case 3:
+        return (qPlane.ptPassagiere * Cities.CalcDistance(VonCity, NachCity) / 1000 / 40);
+        break;
+
+        // Frachtauftrag:
+    case 4:
+        return (Sim.Players.Players[PlayerNum].Frachten[ObjectId].Praemie);
+        break;
+
+    default: // Eigentlich unmöglich:
+        return (0);
+    }
+
+    return (0);
+}
+
+//--------------------------------------------------------------------------------------------
+// Aus City.cpp
+//--------------------------------------------------------------------------------------------
+
+//--------------------------------------------------------------------------------------------
+// Berechnet die Entfernung zweier beliebiger Städte: (in Meter)
+//--------------------------------------------------------------------------------------------
+SLONG CITIES::CalcDistance(SLONG CityId1, SLONG CityId2) {
+    if (HashTable.AnzEntries() == 0) {
+        HashTable.ReSize(AnzEntries() * AnzEntries());
+        HashTable.FillWith(0);
+    }
+
+    if (CityId1 >= 0x1000000) {
+        CityId1 = (*this)(CityId1);
+    }
+    if (CityId2 >= 0x1000000) {
+        CityId2 = (*this)(CityId2);
+    }
+
+    if (HashTable[SLONG(CityId1 + CityId2 * AnzEntries())] != 0) {
+        SLONG rc = HashTable[SLONG(CityId1 + CityId2 * AnzEntries())];
+
+        return (min(rc, 16440000));
+    }
+
+    FXYZ Vector1;      // Vektor vom Erdmittelpunkt zu City1
+    FXYZ Vector2;      // Vektor vom Erdmittelpunkt zu City2
+    FLOAT Alpha = NAN; // Winkel in Grad zwischen den Vektoren (für Kreissegment)
+
+    // Berechnung des ersten Vektors:
+    Vector1.x = static_cast<FLOAT>(cos((*this)[CityId1].GlobusPosition.x * 3.14159 / 180.0));
+    Vector1.z = static_cast<FLOAT>(sin((*this)[CityId1].GlobusPosition.x * 3.14159 / 180.0));
+
+    Vector1.y = static_cast<FLOAT>(sin((*this)[CityId1].GlobusPosition.y * 3.14159 / 180.0));
+
+    Vector1.x *= sqrt(1 - Vector1.y * Vector1.y);
+    Vector1.z *= sqrt(1 - Vector1.y * Vector1.y);
+
+    // Berechnung des zweiten Vektors:
+    Vector2.x = static_cast<FLOAT>(cos((*this)[CityId2].GlobusPosition.x * 3.14159 / 180.0));
+    Vector2.z = static_cast<FLOAT>(sin((*this)[CityId2].GlobusPosition.x * 3.14159 / 180.0));
+
+    Vector2.y = static_cast<FLOAT>(sin((*this)[CityId2].GlobusPosition.y * 3.14159 / 180.0));
+
+    Vector2.x *= sqrt(1 - Vector2.y * Vector2.y);
+    Vector2.z *= sqrt(1 - Vector2.y * Vector2.y);
+
+    // Berechnung des Winkels zwischen den Vektoren:
+    Alpha = static_cast<FLOAT>(acos((Vector1.x * Vector2.x + Vector1.y * Vector2.y + Vector1.z * Vector2.z) / Vector1.abs() / Vector2.abs()) * 180.0 / 3.14159);
+
+    // Berechnung der Länge des Kreissegments: (40040174 = Äquatorumfang)
+    HashTable[SLONG(CityId1 + CityId2 * AnzEntries())] = SLONG(fabs(Alpha) * 40040174.0 / 360.0);
+
+    SLONG rc = HashTable[SLONG(CityId1 + CityId2 * AnzEntries())];
+
+    return (min(rc, 16440000));
+}
+
+//--------------------------------------------------------------------------------------------
+// Berechnet die Dauer eines Fluges:
+//--------------------------------------------------------------------------------------------
+SLONG CITIES::CalcFlugdauer(SLONG CityId1, SLONG CityId2, SLONG Speed) {
+    SLONG d = (CalcDistance(CityId1, CityId2) / Speed + 999) / 1000 + 1 + 2 - 2;
+
+    if (d < 2) {
+        d = 2;
+    }
+
+    return (d);
+}
+
+//--------------------------------------------------------------------------------------------
+// Gibt eine zufällige Stadt zurück:
+//--------------------------------------------------------------------------------------------
+SLONG CITIES::GetRandomUsedIndex(TEAKRAND *pRand) {
+    SLONG c = 0;
+    SLONG n = 0;
+
+    for (c = AnzEntries() - 1; c >= 0; c--) {
+        if (IsInAlbum(c) != 0) {
+            n++;
+        }
+    }
+
+    if (pRand != nullptr) {
+        n = pRand->Rand(n) + 1;
+    } else {
+        n = (rand() % n) + 1;
+    }
+
+    for (c = AnzEntries() - 1; c >= 0; c--) {
+        if (IsInAlbum(c) != 0) {
+            n--;
+            if (n == 0) {
+                return (c);
+            }
+        }
+    }
+
+    redprintf("DebugBreak() called");
+    return (0);
+}
+
+//--------------------------------------------------------------------------------------------
+// Gibt die Nummer der Stadt mit dem angegebnen Namen zurück:
+//--------------------------------------------------------------------------------------------
+ULONG CITIES::GetIdFromName(const char *Name) {
+    SLONG c = 0;
+
+    for (c = 0; c < AnzEntries(); c++) {
+        if ((IsInAlbum(c) != 0) && stricmp(Name, (LPCTSTR)at(c).Name) == 0) {
+            return (GetIdFromIndex(c));
+        }
+    }
+
+    TeakLibW_Exception(FNL, ExcNever);
+    return (0);
+}
+
+//--------------------------------------------------------------------------------------------
+// Gibt die Nummer der Stadt mit dem angegebnen Namen zurück:
+//--------------------------------------------------------------------------------------------
+ULONG CITIES::GetIdFromNames(const char *Name, ...) {
+    SLONG c = 0;
+
+    va_list va_marker;
+    LPCTSTR tmp = Name;
+    for (va_start(va_marker, Name); tmp != (nullptr); tmp = va_arg(va_marker, LPCTSTR)) {
+        for (c = 0; c < AnzEntries(); c++) {
+            if ((IsInAlbum(c) != 0) && stricmp(tmp, (LPCTSTR)at(c).Name) == 0) {
+                return (GetIdFromIndex(c));
+            }
+        }
+    }
+
+    TeakLibW_Exception(FNL, ExcNever);
+    return (0);
+}
+
+//--------------------------------------------------------------------------------------------
+// Gibt eine zufällige Stadt von diesem AreaCode zurück:
+//--------------------------------------------------------------------------------------------
+SLONG CITIES::GetRandomUsedIndex(SLONG AreaCode, TEAKRAND *pRand) {
+    SLONG c = 0;
+    SLONG n = 0;
+
+    for (c = AnzEntries() - 1; c >= 0; c--) {
+        if ((IsInAlbum(c) != 0) && (*this)[c].Areacode == AreaCode) {
+            n++;
+        }
+    }
+
+    if (pRand != nullptr) {
+        n = pRand->Rand(n) + 1;
+    } else {
+        n = (rand() % n) + 1;
+    }
+
+    for (c = AnzEntries() - 1; c >= 0; c--) {
+        if ((IsInAlbum(c) != 0) && (*this)[c].Areacode == AreaCode) {
+            n--;
+            if (n == 0) {
+                return (c);
+            }
+        }
+    }
+
+    redprintf("DebugBreak() called");
+    return (0);
+}
diff --git a/compat_misc.h b/compat_misc.h
new file mode 100644
index 0000000..411ded0
--- /dev/null
+++ b/compat_misc.h
@@ -0,0 +1,34 @@
+#ifndef COMPAT_MISC_H_
+#define COMPAT_MISC_H_
+
+#include "compat_album.h"
+#include "defines.h"
+
+//--------------------------------------------------------------------------------------------
+// Aus Debug.cpp
+//--------------------------------------------------------------------------------------------
+
+void HercPrintf(SLONG, const char *Format, ...);
+void HercPrintf(const char *Format, ...);
+void HercPrintfRed(const char *Format, ...);
+void HercPrintfGreen(const char *Format, ...);
+#define hprintf HercPrintf
+#define redprintf HercPrintfRed
+#define greenprintf HercPrintfGreen
+
+//--------------------------------------------------------------------------------------------
+// Aus Misc.cpp
+//--------------------------------------------------------------------------------------------
+
+SLONG ReadLine(BUFFER_V<UBYTE> &Buffer, SLONG BufferStart, char *Line, SLONG LineLength);
+__int64 StringToInt64(const CString &String);
+CString FullFilename(const CString &Filename, const CString &PathString);
+CString Insert1000erDots(SLONG Value);
+
+//--------------------------------------------------------------------------------------------
+// Berechnet, wieviel ein Flug kostet:
+//--------------------------------------------------------------------------------------------
+SLONG CalculateFlightKerosin(SLONG VonCity, SLONG NachCity, SLONG Verbrauch, SLONG Geschwindigkeit);
+SLONG CalculateFlightCostNoTank(SLONG VonCity, SLONG NachCity, SLONG Verbrauch, SLONG Geschwindigkeit);
+
+#endif // COMPAT_MISC_H_
diff --git a/defines.h b/defines.h
new file mode 100644
index 0000000..2f171e8
--- /dev/null
+++ b/defines.h
@@ -0,0 +1,1025 @@
+#ifndef DEFINES_H_
+#define DEFINES_H_
+
+#include <cstdint>
+
+//============================================================================================
+// Defines.h - globale Konstanten:
+//============================================================================================
+
+// Bei DEMO werden folgende Änderungen gemacht:
+// * Keine Werbeagentur, Insel, Nasa
+// * Exception, wenn der Boss für die höheren Missionen spricht
+// * Keine Voices
+// * Beschränkung auf 100 Tage
+// #define DEMO            //Beschränkung der Missionen und einiges mehr
+// #define NO_D_VOICES     //Keine deutschen Voices, Sprechblasen werden eingeschaltet
+// #define NO_E_VOICES     //Keine englischen Voices, Sprechblasen werden eingeschaltet
+// #define NO_N_VOICES     //Keine niernerländischen Voices, Sprechblasen werden eingeschaltet
+// #define NO_INTRO        //Kein Intro, d.h. er wird übersprungen
+
+// #define VOICES_OPTIONAL //Voices werden verwendet, wenn sie da sind; ansonsten auch nicht schlimm
+
+// Meine (konsequenten) Variablentypen
+typedef uint16_t UWORD;
+typedef int16_t SWORD;
+
+typedef unsigned char UBYTE;
+typedef signed char SBYTE;
+
+#ifdef XWIN32   /* TODO */
+typedef int32_t SLONG;
+#else
+typedef int32_t SLONG;
+typedef uint32_t ULONG;
+
+typedef ULONG DWORD;
+typedef ULONG COLORREF;
+typedef SLONG BOOL;
+typedef ULONG UINT;
+typedef UBYTE BYTE;
+
+typedef float FLOAT;
+typedef double DOUBLE;
+
+typedef const wchar_t *LPCWSTR;
+typedef wchar_t *LPWSTR;
+
+typedef const char *LPCTSTR;
+typedef char *LPTSTR;
+
+// typedef long long __int64;
+
+typedef struct tagPOINT {
+    SLONG x;
+    SLONG y;
+} POINT;
+
+typedef struct tagRECT {
+    SLONG left;
+    SLONG top;
+    SLONG right;
+    SLONG bottom;
+} RECT;
+#endif
+
+class CPoint : public tagPOINT {
+  public:
+    CPoint() { x = y = 0; }
+
+    CPoint(const CPoint &initPoint) {
+        x = initPoint.x;
+        y = initPoint.y;
+    }
+
+    CPoint(SLONG initX, SLONG initY) {
+        x = initX;
+        y = initY;
+    }
+
+    CPoint(SLONG dwPoint) {
+        x = dwPoint & 0xFFFF;
+        y = (dwPoint >> 16) & 0xFFFF;
+    }
+};
+
+class CRect : public tagRECT {
+  public:
+    CRect() { left = top = right = bottom = 0; }
+
+    CRect(const RECT &srcRect) {
+        left = srcRect.left;
+        top = srcRect.top;
+        right = srcRect.right;
+        bottom = srcRect.bottom;
+    }
+
+    CRect(SLONG l, SLONG t, SLONG r, SLONG b) {
+        left = l;
+        top = t;
+        right = r;
+        bottom = b;
+    }
+
+    SLONG Width() const { return right - left; }
+    SLONG Height() const { return bottom - top; }
+};
+
+inline CRect operator+(CRect r, const CPoint &p) { return CRect(r.left + p.x, r.top + p.y, r.right + p.x, r.bottom + p.y); }
+
+inline CRect operator-(CRect r, const CPoint &p) { return CRect(r.left - p.x, r.top - p.y, r.right - p.x, r.bottom - p.y); }
+
+inline bool operator==(const CPoint &lhs, const CPoint &rhs) { return lhs.x == rhs.x && lhs.y == rhs.y; }
+
+inline bool operator!=(const CPoint &lhs, const CPoint &rhs) { return !(lhs == rhs); }
+
+// Was wohl:
+#define FEMALE 0
+#define MALE 1
+
+// Generelles
+#define CUSTOMERS_PER_PERSON 15  // Eine Person (Bildschirm) repräsentiert 10 Kunden
+#define CUSTOMERS_PER_PERSONB 45 // Wenn schon 100 an Bord sind, geht es hiermit weiter
+#define DEBT_LIMIT -1000000      // Max. Kontokorrentkredit
+#define DEBT_WARNLIMIT1 -500000  // Warnung: Limit ist 1 Mio
+#define DEBT_WARNLIMIT2 -1000000 // Warnung: Kein weiterer Kredit
+#define DEBT_WARNLIMIT3 -3000000 // Warnung: Konkurs
+#define DEBT_GAMEOVER -5000000   // Konkurs
+#define MOODCOUNT_START 60
+#define BUILDHASHSIZE 320
+#define DAYS_WITHOUT_LAPTOP 7
+
+// Der Einfachheit halber Maximalwerte für ein paar Tabellen:
+#define MAX_BODIES 30
+#define MAX_TYCOONS 30
+#define MAX_PLANETYPES 80
+#define MAX_BRICKS 340
+#define MAX_CITIES 80
+#define MAX_CLANS 90
+#define MAX_SPECIALS 128 // Zahl der Gates, Rooms, Check-Ins
+#define MAX_ROUTES 370   // Zahl der vordefinierten Flugrouten
+#define MAX_PNAMES1 200
+#define MAX_PNAMES2 100
+#define MAX_WORKERS 350 // Maximale Zahl der Angestellten
+
+// Sprache:
+#define LANGUAGE_D 0   // D-Deutsch
+#define LANGUAGE_E 1   // E-Englisch
+#define LANGUAGE_F 2   // F-Französisch
+#define LANGUAGE_T 3   // T-Taiwanesisch
+#define LANGUAGE_P 4   // P-Polnisch
+#define LANGUAGE_N 5   // N-Netherlands
+#define LANGUAGE_I 6   // I-Italienisch
+#define LANGUAGE_S 7   // S-Spanisch
+#define LANGUAGE_O 8   // O-Portugisisch
+#define LANGUAGE_B 9   // B-Brasiliasnisch (Fremdproduktion)
+#define LANGUAGE_1 10  // J-noch frei
+#define LANGUAGE_2 11  // K-noch frei
+#define LANGUAGE_3 12  // L-noch frei
+#define LANGUAGE_4 13  // M-noch frei
+#define LANGUAGE_5 14  // N-noch frei
+#define LANGUAGE_6 15  // Q-noch frei
+#define LANGUAGE_7 16  // R-noch frei
+#define LANGUAGE_8 17  // T-noch frei
+#define LANGUAGE_9 18  // U-noch frei
+#define LANGUAGE_10 19 // V-noch frei
+
+// Die Bitmaps für jedes Flugzeug:
+#define PLANE_SIDE 1      // Die Seitenansicht
+#define PLANE_ICON 2      // Ikonifizierte Ansicht des Flugzeuges
+#define PLANE_BLUEPRINT 3 // Technische Zeichnung von oben
+
+// Die Schwierigkeitsgrade fürs Spiel:
+#define DIFF_TUTORIAL 0 // Tutorium: 3 Aufträge
+#define DIFF_FIRST 1    // 5000 Passagiere befördern; keine
+#define DIFF_EASY 2
+#define DIFF_NORMAL 3
+#define DIFF_HARD 4
+#define DIFF_FINAL 5 // Rakete zusammenbauen
+
+#define DIFF_FREEGAME -1
+#define DIFF_FREEGAMEMAP 7
+
+#define DIFF_ADDON 10   // Keine Mission, sondern nur ein Vergleichsmarker
+#define DIFF_ADDON01 11 // Fracht: x Tonnen
+#define DIFF_ADDON02 12 // Sanierung einer bankrotten Fluglinie
+#define DIFF_ADDON03 13 // Fracht: Hilfsflüge x Tonnen
+#define DIFF_ADDON04 14 // Flugkilometer
+#define DIFF_ADDON05 15 // Kein Reisebüro
+#define DIFF_ADDON06 16 // Alles modernisieren
+#define DIFF_ADDON07 17 // Aktienkurs
+#define DIFF_ADDON08 18 // Viele Aufträge
+#define DIFF_ADDON09 19 // Service & Luxus
+#define DIFF_ADDON10 20 // Weltraumstation
+
+#define DIFF_ATFS 40   // Keine Mission, sondern nur ein Vergleichsmarker
+#define DIFF_ATFS01 41 // Back again
+#define DIFF_ATFS02 42 // Sicher ist sicher
+#define DIFF_ATFS03 43 // Schnell und viel
+#define DIFF_ATFS04 44 // Safety first
+#define DIFF_ATFS05 45 // Schnell und viel mehr
+#define DIFF_ATFS06 46 // Krisenmanagement
+#define DIFF_ATFS07 47 // Schwarzer Freitag
+#define DIFF_ATFS08 48 // Das 3 Liter Flugzeug
+#define DIFF_ATFS09 49 // Die Kerosin Krise
+#define DIFF_ATFS10 50 // Der Tycoon
+
+// Die Art eines geplanten/durchgeführten Fluges:
+#define FLUGTYPE_AUFTRAG 1
+#define FLUGTYPE_EIGENFLUG 2
+#define FLUGTYPE_LEERFLUG 3
+#define FLUGTYPE_REPARATUR 4
+
+// Die Dinge, die man dabei haben kann:
+#define ITEM_NONE 0xff     // Leereintrag
+#define ITEM_LAPTOP 0      // Der Laptop fürs Scheduling
+#define ITEM_HANDY 1       // Telefon für Gespräche
+#define ITEM_NOTEBOOK 2    // Notizbuch für die Warp-Funktion
+#define ITEM_FILOFAX 2     // Synonym
+#define ITEM_MG 3          // Für ArabAir
+#define ITEM_BIER 4        // Für Mechaniker
+#define ITEM_ZIGARRE 5     //
+#define ITEM_OEL 6         // Öl für den Globus
+#define ITEM_POSTKARTE 7   //
+#define ITEM_TABLETTEN 8   //
+#define ITEM_SPINNE 9      //
+#define ITEM_DART 10       //
+#define ITEM_DISKETTE 11   //
+#define ITEM_BH 12         //
+#define ITEM_HUFEISEN 13   //
+#define ITEM_PRALINEN 14   //
+#define ITEM_PRALINEN_A 15 //
+#define ITEM_PAPERCLIP 16  //
+#define ITEM_GLUE 17       //
+#define ITEM_GLOVE 18      //
+#define ITEM_REDBULL 19    //
+#define ITEM_STINKBOMBE 20 //
+#define ITEM_GLKOHLE 21    //
+#define ITEM_KOHLE 22      //
+#define ITEM_ZANGE 23      //
+#define ITEM_PARFUEM 24    //
+#define ITEM_XPARFUEM 25   //
+
+// Die Eingabegeräte:
+#define DEVICE_MOUSE 1
+#define DEVICE_JOYSTICK1 2
+#define DEVICE_JOYSTICK2 3
+#define DEVICE_KEYBOARD 4
+
+// Der aktuelle Initialisierungszustand der Sim-Daten
+#define GAMESTATE_BOOT 0     // Direkt nach Programmstart; Inhalt zufällig
+#define GAMESTATE_TITLE 1    // Titelbild/Intro wurde gezeigt
+#define GAMESTATE_INIT 2     // Startangaben (Schwierigkeitsgraf, ..) wurden gemacht
+#define GAMESTATE_PLAYING 3  // Es wird gespielt
+#define GAMESTATE_QUIT 4     // Das Spiel wird verlassen
+#define GAMESTATE_CREDITS 5  // Die Credits
+#define GAMESTATE_OPTIONS 6  // Die Optionen
+#define GAMESTATE_INTRO 7    // Der gerenderte Intro
+#define GAMESTATE_OUTRO 8    // Der gerenderte Outro
+#define GAMESTATE_OUTRO2 9   // Der gerenderte Outro vom Add-On
+#define GAMESTATE_WORKING 32 // Wird gerade von einem parallelen Fenster verändert
+#define GAMESTATE_DONE 64    // Wurde gerade verändert. Der alte Pointer kann gelöscht werden
+#define GAMESTATE_PAUSED 128 // Zusätzliches Pauseflag
+
+// Die verschiedenen Editoren:
+#define EDITOR_NONE 0   // Kein Editor, sondern Flughafenansicht
+#define EDITOR_BUILDS 1 // Die baulichen Objekte des Flughafens
+#define EDITOR_TEST 2   // Der Editor zum Testen der Links
+#define EDITOR_NODES 3  // Der Editor für die Nodes
+#define EDITOR_LINKS 4  // Der Editor für die Node-Verbindungen
+
+// Die verschiendenen Zustände der Personen
+#define PERSON_BROWSING 0          // Person strohmert nur herrum
+#define PERSON_2CHECKIN 1          // Person will zum Check-In
+#define PERSON_CHECKINGIN 2        // Person steht in der Schlange
+#define PERSON_2WAITROOM 3         // Person will zum Warteraum
+#define PERSON_WAITING 4           // Person wartet im Warteraum
+#define PERSON_BOARDING 5          // Person geht an Bord
+#define PERSON_SITWAITING 6        // Person sitzt & wartet im Warteraum
+#define PERSON_ENTERINGPL 7        // Person geht ins Flugzeug
+#define PERSON_LEAVINGPL 8         // Person kommt aus dem Flugzeug
+#define PERSON_2SHOP 10            // Person sucht ein Geschäft
+#define PERSON_SHOPPING 11         // Person kauft im Geschäft ein
+#define PERSON_EXSHOP 12           // Person geht zum Eingang/Ausgang
+#define PERSON_DROPPING_SUICASE 13 // Person läßt den Koffer fallen
+#define PERSON_2CHECKIN_EXIT 14    // Person will aus dem Check-In Bereich raus
+#define PERSON_WAYPOINTING 15      // Person geht zum nächsten WayPoint
+#define PERSON_2DURCHLEUCHTER 16   // Person geht durch den Durchleuchter am Gate
+#define PERSON_2EXIT 30            // Person such den Ausgang
+#define PERSON_LEAVING 31          // Person wird demnächst aussortiert
+#define PERSON_TALKING 32          // Person schnackt mit Spieler
+#define PERSON_BROWSEFLAG 64       // Person stöbert und läßt Platz für viele andere
+#define PERSON_WAITFLAG 128        // zusätzliches Flag, wenn Person nur ab & zu betreut wird
+
+// Die verschiedenen Clantypen:
+#define CLAN_FEMALE 10
+#define CLAN_MALE 11
+#define CLAN_BROWNFEMALE 18
+#define CLAN_BROWNMALE 19
+#define CLAN_PLAYER1 21
+#define CLAN_PLAYER2 22
+#define CLAN_PLAYER3 23
+#define CLAN_PLAYER4 24
+#define CLAN_SUITCASE 30
+#define CLAN_ANIMATION 40 // Einige spezielle Animationen werden auch als Clan verwaltet
+
+// Der Verwendungszweck der Raumnummern:
+#define ROOM_AIRPORT 1         // Der Flughafen an sich:
+#define ROOM_OPTIONS 2         // Das Optionsmenü (Der Ausgang)
+#define ROOM_STAIRSVON 50      // Bereich für...
+#define ROOM_STAIRSBIS 55      //...alle Treppen
+#define ROOM_STAIRS1UP 50      // Treppen nach oben fangen hier an
+#define ROOM_STAIRS1DOWN 51    // Treppen nach unten fangen hier an
+#define ROOM_STAIRS2UP 52      // Treppen nach oben fangen hier an
+#define ROOM_STAIRS2DOWN 53    // Treppen nach unten fangen hier an
+#define ROOM_STAIRS3UP 54      // Treppen nach oben fangen hier an
+#define ROOM_STAIRS3DOWN 55    // Treppen nach unten fangen hier an
+#define ROOM_GLOBE 6           // Globus
+#define ROOM_LAPTOP 7          // Laptop
+#define ROOM_ABEND 8           // Feierabend und Tagesanfang
+#define ROOM_BURO_A 10         // Spieler1
+#define ROOM_PERSONAL_A 11     // Spieler1
+#define ROOM_BURO_B 20         // Spieler2
+#define ROOM_PERSONAL_B 21     // Spieler2
+#define ROOM_BURO_C 30         // Spieler3
+#define ROOM_PERSONAL_C 31     // Spieler3
+#define ROOM_BURO_D 40         // Spieler4
+#define ROOM_PERSONAL_D 41     // Spieler4
+#define ROOM_SHOP1 80          // Ein Raum zur Zierde (Duty Free)
+#define ROOM_SHOP2 81          // Ein Raum zur Zierde
+#define ROOM_SHOP3 82          // Ein Raum zur Zierde
+#define ROOM_SHOP4 83          // Ein Raum zur Zierde
+#define ROOM_RICKS 84          // Ein Raum zur Zierde
+#define ROOM_ROUTEBOX 85       // Der Kasten mit den Routen
+#define ROOM_BANK 100          // Das Kreditinstitut
+#define ROOM_KIOSK 101         // Der Zeitungsstand
+#define ROOM_MUSEUM 102        // Das Museum mit den gebrauchten Flugzeugen
+#define ROOM_LAST_MINUTE 103   // Der Schalter der Last-Minute Agentur
+#define ROOM_ARAB_AIR 104      // Der Schalter der ominösen Fluglinie
+#define ROOM_MAKLER 105        // Der Makler für neue Flugzeug
+#define ROOM_AUFSICHT 107      // Die Flughafenaufsicht beim Cheffe vom Airport
+#define ROOM_TAFEL 108         // Die Tafel in der Flugaufsicht
+#define ROOM_WERBUNG 109       // Werbeagentur
+#define ROOM_WERKSTATT 110     // Werkstatt
+#define ROOM_REISEBUERO 111    // Das Reisebüro der anderen Linien
+#define ROOM_SABOTAGE 112      // Raum für die Sabotage
+#define ROOM_WC_F 113          // Das Damen-WC
+#define ROOM_WC_M 114          // Das Herren-WC
+#define ROOM_NASA 115          // Das Büro der Nasa, wo man Dinge kaufen kann
+#define ROOM_INSEL 116         // Die Raketenabschußrampe
+#define ROOM_WORLD 117         // Die Weltkugel für internationale Gespräche
+#define ROOM_RUSHMORE 118      // Die Weltkugel für internationale Gespräche
+#define ROOM_STATISTICS 119    // Armin's Statistikliebling
+#define ROOM_PLANEPROPS 120    // Die Planeproperties
+#define ROOM_FRACHT 121        // Der Frachtschalter
+#define ROOM_WELTALL 122       // Weltall und Raumstations
+#define ROOM_SECURITY 123      // Der Sicherheitsraum
+#define ROOM_EDITOR 124        // Der Raum des Flugzeugeditors
+#define ROOM_DESIGNER 125      // Der Raum vor dem Flugzeugeditor
+#define ROOM_FLIGHTDISPLAY 140 // 140-169 bzw. 170-199 sind reserviert für die Fluganzeigetafeln
+#define ROOM_REISE_X1 200      // Reisebüro für Gäste #1
+#define ROOM_REISE_X2 201      // Reisebüro für Gäste #2
+#define ROOM_REISE_X3 202      // Reisebüro für Gäste #3
+#define ROOM_REISE_X4 203      // Reisebüro für Gäste #4
+#define ROOM_LASTMIN_X1 210    // LastMinute für Gäste #1
+#define ROOM_LASTMIN_X2 211    // LastMinute für Gäste #2
+#define ROOM_LASTMIN_X3 212    // LastMinute für Gäste #3
+#define ROOM_LASTMIN_X4 213    // LastMinute für Gäste #4
+#define ROOM_BELT_X1 220       // Kofferband #1
+#define ROOM_BELT_X2 221       // Kofferband #2
+#define ROOM_BELT_X3 222       // Kofferband #3
+#define ROOM_BELT_X4 223       // Kofferband #4
+#define ROOM_BELT_X5 224       // Kofferband #5
+#define ROOM_BELT_X6 225       // Kofferband #6
+#define ROOM_BELT_X7 226       // Kofferband #7
+#define ROOM_BELT_X8 227       // Kofferband #8
+#define ROOM_BELT_X9 228       // Kofferband #9
+#define ROOM_BELT_X10 229      // Kofferband #10
+#define ROOM_MONITOR1 230      // Fluglisten-Monitor #1 (für Passagiere)
+#define ROOM_MONITOR2 231      // Fluglisten-Monitor #2 (für Passagiere)
+#define ROOM_MONITOR3 232      // Fluglisten-Monitor #3 (für Passagiere)
+#define ROOM_MONITOR4 233      // Fluglisten-Monitor #4 (für Passagiere)
+#define ROOM_MONITOR5 234      // Fluglisten-Monitor #5 (für Passagiere)
+#define ROOM_MONITOR6 235      // Fluglisten-Monitor #6 (für Passagiere)
+#define ROOM_MONITOR7 236      // Fluglisten-Monitor #7 (für Spieler)
+#define ROOM_MONITOR8 237      // Fluglisten-Monitor #8 (für Spieler)
+#define ROOM_MONITOR9 238      // Fluglisten-Monitor #9 (für Spieler)
+#define ROOM_PHONE1 240        // Öffentliches Telefon #1
+#define ROOM_PHONE2 241        // Öffentliches Telefon #2
+#define ROOM_PHONE3 242        // Öffentliches Telefon #3
+#define ROOM_PHONE4 243        // Öffentliches Telefon #4
+#define ROOM_ELECTRO 244       // Der Colaautomat
+#define ROOM_AIRPORT_EXIT 250  // Flughafenausgang
+#define ROOM_WALL 254          // Mauer, Spieler muß davor stehen
+#define ROOM_ANTIMARKER 255    // Löscht eine Markierung; für Löcherm z.B. für Briefkasten
+#define ROOM_TITLE 900         //
+#define ROOM_ENTERING 1024     // Flag: Spieler betritt Raum
+#define ROOM_LEAVING 2048      // Flag: Spieler verläßt Raum
+
+// Die Fenstermaße:
+#define WIN_LO 1   // Links oben
+#define WIN_RO 2   // Rechts oben
+#define WIN_LU 4   // Links unten
+#define WIN_RU 8   // Rechts unten
+#define WIN_O 3    // Oben
+#define WIN_U 12   // Unten
+#define WIN_BIG 15 // Vollbild
+
+// Art der Verkehrsbehinderung (Obstacles = Hindernisse)
+#define OBST_NONE 00           // Kein Hindernis
+#define OBST_POINT 01          // Punktförmiges Hindernis
+#define OBST_WIDE 02           // Breites Hindernis
+#define OBST_SITPOINT 03       // Punktförmiges Hindernis (Sitz)
+#define OBST_HORIZONTAL 10     // Horizontale Abgrenzung
+#define OBST_VERTIKAL 11       // Vertikale Abgrenzung
+#define OBST_BIGVERTIKAL 12    // Große vertikale Abgrenzung
+#define OBST_HORIZONTALEXIT 20 // Horizontale Ausgang in der Fensterreihe hinten
+#define OBST_SHOPFRONT 21      // Der Eingang zu einem Geschäft
+#define OBST_STAIRFRONT 22     // Der Eingang zur Treppe
+#define OBST_BUROFRONT_R 23    // Der Eingang zum Büro (Eingang rechts)
+#define OBST_NOENTRY1 24       // Kein Eingang (z.B. wegen Kiosk)
+#define OBST_NOENTRY2 25       // Kein Eingang (z.B. wegen Arab-Air)
+#define OBST_MUSEUM 26         // Der Eingang zum Museum
+#define OBST_BUROFRONT_L 27    // Der Eingang zum Büro (Eingang links)
+#define OBST_UP 40             // Pfeil nach oben
+#define OBST_RIGHT 41          // Pfeil nach rechts
+#define OBST_DOWN 42           // Pfeil nach unten
+#define OBST_LEFT 43           // Pfeil nach links
+#define OBST_RUNE 99           // Kein echtes Hindernis sondern eine Markierungs-Rune
+
+// Die Rune-Ids:
+#define RUNE_CREATION 2000        // Creation Node
+#define RUNE_PCREATION 2001       // Player Creation Node
+#define RUNE_DESTRUCTION 2002     // Der Ausgang
+#define RUNE_PCREATION2 2003      // Player Creation Node beim Büro
+#define RUNE_PDESTRUCTION 2003    // Der Ausgang für den Spieler
+#define RUNE_UP 2010              // Pflicht: nach Norden
+#define RUNE_RIGHT 2011           // Pflicht: nach Osten
+#define RUNE_SOUTH 2012           // Pflicht: nach Süden
+#define RUNE_LEFT 2013            // Pflicht: nach Westen
+#define RUNE_BELT_RIGHT 2020      // Laufband nach rechts
+#define RUNE_BELT_LEFT 2021       // Laufband nach links
+#define RUNE_WESTEAST 2022        // Pflicht: West oder Ost
+#define RUNE_NORTHSOUTH 2023      // Pflicht: Norden oder Süden
+#define RUNE_NOPLAYER 2025        // Verboten für Spieler
+#define RUNE_NOCLIENT 2026        // Verboten für Kunden
+#define RUNE_CHECKIN 2030         // An dieser Stelle wird eingecheckt
+#define RUNE_2CHECKIN 2031        // Hier beginnt die Warteschlange
+#define RUNE_2CHECKIN_EXIT 2044   // Rechtes Ende des Check-Ins
+#define RUNE_DURCHLEUCHTER 2045   // Der Durchleuchter
+#define RUNE_SHOP 2032            // An dieser Stelle ist der Shop
+#define RUNE_2SHOP 2033           // Hier ist der Shop-Eingang
+#define RUNE_WAITPLANE 2040       // An dieser Stelle besteigt man das Flugzeug
+#define RUNE_DROPSUITCASE 2041    // Hier gibt der Spieler den Koffer ab
+#define RUNE_EXIT_SUITCASE 2042   // Hier verschwindet der Koffer im Nirvana
+#define RUNE_CREATE_SUITCASE 2043 // Hier wird ein Koffer erzeugt
+#define RUNE_WAIT 2034            // An dieser Stelle ist der Knick im Gang zum Flugzeug
+#define RUNE_2WAIT 2035           // Hier ist der Eingang zum Warteraum
+#define RUNE_UPRIGHT 2036         // Pflicht: nach Norden o. Osten
+#define RUNE_RIGHTSOUTH 2037      // Pflicht: nach Osten o. Süden
+#define RUNE_SOUTHLEFT 2038       // Pflicht: nach Süden o. Westen
+#define RUNE_LEFTUP 2039          // Pflicht: nach Westen o. Norden
+#define RUNE_LEFTEND 2050         // linker Scrollbegrenzer
+#define RUNE_RIGHTEND 2051        // rechter Scrollbegrenzer
+#define RUNE_WAYPOINT_START 2054  // WayPoint-Creation Rune
+#define RUNE_WAYPOINT 2055        // WayPoint
+#define RUNE_WAYPOINT_G 2056      // WayPoint+Gimmick
+#define RUNE_WAYPOINT_WAIT 2057   // WayPoint: Wait für 3 Seconds
+#define RUNE_NOLEFT 2060          // kein Weg nach links
+#define RUNE_NODOWN 2061          // kein Weg nach süden
+#define RUNE_NOWAY 2062           // kein Weg in diese Kachel
+#define RUNE_AREALO 2063          // Klick-Area Links/Oben
+#define RUNE_AREARU 2064          // Klick-Area Rechts/Unten
+#define RUNE_CLIPFULL 2065        // von hier bis nach rechts
+#define RUNE_CLIPMIDDLE 2066      // Clipping Areas wirken immer
+#define RUNE_CLIPNONE 2067        // zur nächsten Area
+#define RUNE_CONDBLOCK 2070       // Conditional Block
+
+#define BRICK_ELECTRO 303        // Colaautomat
+#define BRICK_KASTEN 471         // Kofferschlucker
+#define BRICK_SCANNER_DARKLY 283 // Durchleuchter für Skelette
+
+// Die Gründe, warum eine Person am Flughafen sein kann:
+#define REASON_SHOPPING 50      // Will nur in Geschäfte
+#define REASON_LEAVING 51       // Ist per Flugzeug angekommen und will nur weg
+#define REASON_FLYING 52        // Will per Flugzeug verreisen
+#define REASON_SUITCASE_EXIT 53 // Koffer will nur zum Koffer-Ausgang
+#define REASON_WAYPOINT 54      // Person geht auf einer Reihe von WayPoints
+
+// Die Einheiten
+#define EINH_KM 0
+#define EINH_KMH 1
+#define EINH_M 2
+#define EINH_KN 3
+#define EINH_L 4
+#define EINH_LH 5
+#define EINH_DM 6
+#define EINH_P 7
+#define EINH_J 8
+#define EINH_XDM 9
+#define EINH_KG 10
+#define EINH_T 11
+#define EINH_MIODM 12
+#define EINH_MIO 13
+
+// Die Tip-Typen:
+#define TIP_NONE 0
+#define TIP_CITY 10
+#define TIP_PLANE 20
+#define TIP_BUYPLANE 21
+#define TIP_AUFTRAG 30
+#define TIP_BUYAUFTRAG 31
+#define TIP_BUYAUFTRAGR 32
+#define TIP_BUYFRACHT 33
+#define TIP_FRACHT 34
+#define TIP_ROUTE 40
+#define TIP_BUYROUTE 41
+#define TIP_AKTIE 50
+#define TIP_ITEM 60
+#define TIP_MONEY 70
+#define TIP_AUTOFLUG 90
+
+// Dinge für den Roboter (Computerspieler):
+#define ACTION_NONE 0   // Leereintrag
+#define ACTION_WAIT 100 // Warten - kein Leereintrag!
+#define ACTION_RAISEMONEY 200
+#define ACTION_DROPMONEY 201
+#define ACTION_VISITBANK 202
+#define ACTION_EMITSHARES 203
+#define ACTION_CHECKAGENT1 210 // Last-Minute
+#define ACTION_CHECKAGENT2 211 // Reisebüro
+#define ACTION_CHECKAGENT3 212 // Frachtraum
+#define ACTION_STARTDAY 221    // Geht ins Büro
+#define ACTION_BUERO 244       // Geht ins Büro (MP: Changed to unique number, was same as ACTION_STARTDAY)
+#define ACTION_PERSONAL 222    // Geht ins Personalbüro
+#define ACTION_VISITARAB 230
+#define ACTION_VISITKIOSK 231
+#define ACTION_VISITMECH 232
+#define ACTION_VISITMUSEUM 233
+#define ACTION_VISITDUTYFREE 234
+#define ACTION_VISITAUFSICHT 235
+#define ACTION_VISITNASA 236
+#define ACTION_VISITTELESCOPE 237
+#define ACTION_VISITMAKLER 238
+#define ACTION_VISITRICK 239
+#define ACTION_VISITROUTEBOX 240
+#define ACTION_VISITSECURITY 241
+#define ACTION_VISITDESIGNER 242
+#define ACTION_VISITSECURITY2 243
+
+#define ACTION_BUYUSEDPLANE 300
+#define ACTION_BUYNEWPLANE 301
+#define ACTION_WERBUNG 400
+#define ACTION_SABOTAGE 500
+
+#define ACTION_UPGRADE_PLANES 600
+#define ACTION_BUY_KEROSIN 601
+#define ACTION_BUY_KEROSIN_TANKS 602
+#define ACTION_SET_DIVIDEND 603
+#define ACTION_BUYSHARES 604
+#define ACTION_SELLSHARES 605
+#define ACTION_WERBUNG_ROUTES 606
+#define ACTION_CALL_INTERNATIONAL 607
+#define ACTION_VISITROUTEBOX2 608
+
+// Die Arten von Beratern:
+#define BERATERTYP_GIRL 0 // Die Sekretärin
+#define BERATERTYP_PERSONAL 1
+#define BERATERTYP_KEROSIN 2
+#define BERATERTYP_OEL 2
+#define BERATERTYP_ROUTE 3
+#define BERATERTYP_AUFTRAG 4
+#define BERATERTYP_GELD 5
+#define BERATERTYP_INFO 6
+#define BERATERTYP_FLUGZEUG 7
+#define BERATERTYP_FITNESS 8
+#define BERATERTYP_SICHERHEIT 9
+#define WORKER_PILOT 10
+#define WORKER_STEWARDESS 11
+
+// Wo befindet sich ein Worker?
+#define WORKER_RESERVE 100 // Ist in der stillen Reserve
+#define WORKER_JOBLESS 101 // Sucht einen Job
+#define WORKER_EXPIRED 102 // Hat aufgegeben
+
+// Die Leute die sprechen können:
+#define TALKER_NONE -1
+#define TALKER_PERSONAL1a 0 // Die Leute in den Personalräumen
+#define TALKER_PERSONAL1b 1
+#define TALKER_PERSONAL2a 2
+#define TALKER_PERSONAL2b 3
+#define TALKER_PERSONAL3a 4
+#define TALKER_PERSONAL3b 5
+#define TALKER_PERSONAL4a 6
+#define TALKER_PERSONAL4b 7
+#define TALKER_BANKER1 8
+#define TALKER_BANKER2 9
+#define TALKER_MUSEUM 10
+#define TALKER_ARAB 11
+#define TALKER_BOSS 12
+#define TALKER_MAKLER 13
+#define TALKER_MECHANIKER 14
+#define TALKER_WERBUNG 15
+#define TALKER_DUTYFREE 16
+#define TALKER_SABOTAGE 17
+#define TALKER_NASA 18
+#define TALKER_WORLD 19
+#define TALKER_COMPETITOR 20
+#define TALKER_KIOSK 21
+#define TALKER_RICK 22
+#define TALKER_TRINKER 23
+#define TALKER_FRACHT 24
+#define TALKER_SECURITY 25
+#define TALKER_DESIGNER 26
+#define TALKER_ANZ 27
+
+#define TALKER_PASSENGER 998
+#define TALKER_PASSAGIER 998
+#define TALKER_PLAYER 999
+
+// Die Arten auf die man sprechen kann:
+#define MEDIUM_AIR 0   // Man ist im Raum anwesend
+#define MEDIUM_HANDY 1 // Hier gehen Menüs nicht
+
+// Die On-screen Menüs:
+#define MENU_NONE 0
+#define MENU_BANK 1 // Der Kontostand + Kredit
+#define MENU_FILOFAX 2
+#define MENU_PERSONAL 3
+#define MENU_SELLPLANE 4        // Verkauf von Flugzeugen im Museum
+#define MENU_REQUEST 5          // Irgenteine Rückfrage
+#define MENU_BUYPLANE 6         // Kauf beim Makler
+#define MENU_LETTERS 7          // Briefe
+#define MENU_ADROUTE 9          // Welche Route bewerben?
+#define MENU_SETRENDITE 10      // Rendite einstellen
+#define MENU_AKTIE 11           // Aktien kaufen/verkaufen
+#define MENU_EMMISSION 12       // Neue Aktien ausgeben
+#define MENU_FLUEGE 13          // Liste mit allen Flügen
+#define MENU_WC_F 14            // Pseudo-Menü, um die Tastatureingaben zu blockieren
+#define MENU_WC_M 15            // Pseudo-Menü, um die Tastatureingaben zu blockieren
+#define MENU_RENAMEPLANE 16     // Ein Flugzeug umbennen
+#define MENU_GAMEOVER 17        // Spiel ist vorbei; Missionsauswertung
+#define MENU_BRANCHLIST 18      // Telefon: Die Niederlassungen zur Auswahl
+#define MENU_PLAYERLIST 19      // Telefon: Die Spieler zur Auswahl
+#define MENU_AUSLANDSAUFTRAG 20 // Telefon: Die Aufträge aus dem Ausland
+#define MENU_PLANECOSTS 21      // Die Reparaturkosten für die Flugzeuge
+#define MENU_PLANEREPAIRS 22    // Die Reparaturbefehle für die Flugzeuge
+#define MENU_PLANEJOB 23        // Auf welchem Flugzeug arbeitet jemand?
+#define MENU_KEROSIN 25         // Wird das Kerosin freigegeben?
+#define MENU_BUYKEROSIN 26      // Kerosin beim Araber kaufen
+#define MENU_FLIGHTLIST 27      // Liste der vergangenen Flüge
+#define MENU_KONTOAUSZUG 28     // Der Kontoauszug
+#define MENU_SABOTAGEPLANE 29   // Welches Flugzeug will man sabotieren
+#define MENU_SABOTAGEFAX 30     // Ein Fax, daß es Sabotage gab
+#define MENU_PANNEN 31          // Die Liste der Pannen, die die Flugzeuge hatten
+#define MENU_CLOSED 32          // Ein Menü mit den Öffnungszeiten
+#define MENU_EXTRABLATT 33      // Einer der Spieler ist rausgeflogen
+#define MENU_QUITMESSAGE 34     // Wird beim beenden der Demoversion angezeigt
+#define MENU_CHAT 35            // Der Screen zum chatten
+#define MENU_BRIEFING 36        // Zusammenfassung vom Briefing
+#define MENU_BROADCAST 37       // Der Screen zum broadcasten
+#define MENU_CALLITADAY 38      // Ein Spieler will Feierabend machen
+#define MENU_ENTERTCPIP 39      // Host für's Internet eingeben
+#define MENU_SECURITY 41        // Die Security-Features
+#define MENU_RENAMEEDITPLANE 42 // Ein Flugzeug im Editor umbennen
+#define MENU_SABOTAGEROUTE 43   // Welche Route will man übernehmen
+#define MENU_BUYXPLANE 44       // Kauf des Flugzeuges beim Designer
+
+// Die der der MENU_REQUEST Menüs:
+#define MENU_REQUEST_CALLITADAY 1     // Feierabend! Sicher?
+#define MENU_REQUEST_THROWNOUT 2      // In dem Raum ist schon wer
+#define MENU_REQUEST_KILLCITY 3       // Stadt kündigen
+#define MENU_REQUEST_KILLROUTE 4      // Route kündigen
+#define MENU_REQUEST_WRONGROOM 5      // Falscher Raum. Wollen Sie zu ...?
+#define MENU_REQUEST_KILLITEM 6       // Ein Item wegwerfen
+#define MENU_REQUEST_KILLAUFTRAG 7    // Einen Auftrag zurückgeben und die Strafe bezahlen
+#define MENU_REQUEST_KILLAUFTRAG0 8   // Einen Auftrag zurückgeben
+#define MENU_REQUEST_KILLPLAN 9       // Flugplan löschen?
+#define MENU_REQUEST_WRONGROOM2 10    // Wenn der entsprechende Spieler bei einem leeren Büro rausgeflogen ist
+#define MENU_REQUEST_THROWNOUT2 11    // Kein Raum, sondern ein offenes Büro
+#define MENU_REQUEST_RENTROUTE 12     // Wollen Sie die Route mieten
+#define MENU_REQUEST_NORENTROUTE1 13  // Route kann nicht gemietet werden: 3 Gegner
+#define MENU_REQUEST_NORENTROUTE2 14  // Route kann nicht gemietet werden: Keine angrenzende Route
+#define MENU_REQUEST_NORENTROUTE3 15  // Route kann nicht gemietet werden: Wird noch verwendet
+#define MENU_REQUEST_NORENTROUTE4 16  // Route kann nicht gemietet werden: Gerade erst verloren
+#define MENU_REQUEST_FORBIDDEN 17     // Kein Einlaß, weil man vorher zu lange da war
+#define MENU_REQUEST_DESTROYED 18     // Kein Einlaß, weil man vorher zu lange da war
+#define MENU_REQUEST_ITEMS 19         // Nicht genug Platz für Items
+#define MENU_REQUEST_NO_LM 20         // Text: Demoversion
+#define MENU_REQUEST_NO_WERKSTATT 21  // Text: Demoversion
+#define MENU_REQUEST_NO_MAKLER 22     // Text: Demoversion
+#define MENU_REQUEST_NO_SABOTAGE 23   // Text: Demoversion
+#define MENU_REQUEST_NO_WORLD 24      // Text: Demoversion
+#define MENU_REQUEST_NO_PLAYER 25     // Text: Demoversion
+#define MENU_REQUEST_NO_WERBUNG 26    // Text: Demoversion
+#define MENU_REQUEST_KILLFAUFTRAG 27  // Einen Auftrag zurückgeben und die Strafe bezahlen
+#define MENU_REQUEST_KILLFAUFTRAG0 28 // Einen Auftrag zurückgeben
+#define MENU_REQUEST_NOGLUE 30        // Item: Nicht hier verwenden
+#define MENU_REQUEST_NOSTENCH 31      // Item: Nicht hier verwenden
+#define MENU_REQUEST_NET_NUM 32       // Zahl der Spieler stimmt nicht
+#define MENU_REQUEST_NET_LOADONE 33   // Ein Spieler konnte nicht laden
+#define MENU_REQUEST_NET_LOADTHIS 34  // Dieser Spieler konnte nicht laden
+#define MENU_REQUEST_NET_VERSION 35   // Versionskonflikt zwischen zwei AT's mit Netzwerk
+#define MENU_REQUEST_BETATEST 36      // Betatest: Nicht lizensiert
+#define MENU_REQUEST_BETATEST2 37     // Betatest: Veraltet
+#define MENU_REQUEST_KILLPLANE 38     // Flugzeug im Editor komplett löschen
+
+// Die Öffnungszeiten:
+#define MENU_CLOSED_DUTYFREE 0
+#define MENU_CLOSED_ARAB_AIR 1
+#define MENU_CLOSED_LAST_MINUTE 2
+#define MENU_CLOSED_MUSEUM 3
+#define MENU_CLOSED_REISEBUERO 4
+#define MENU_CLOSED_MAKLER 5
+#define MENU_CLOSED_WERBUNG 6
+#define MENU_CLOSED_PROTECTION 7
+#define MENU_CLOSED_NOSECURITY 8 // Wegen Stromausfall kein Security
+
+#define MESSAGE_NORMAL 0  // Kommt in die Queue
+#define MESSAGE_URGENT 1  // An den Anfang der Queue
+#define MESSAGE_COMMENT 2 // Ersetzt bei gleichem Berater
+
+// So kann die Maus aussehen:
+#define CURSOR_NORMAL 0 // Normal
+#define CURSOR_HOT 1    // Click-Fähig
+#define CURSOR_EXIT 3   // Raum verlassen
+#define CURSOR_LEFT 4   // Man kann blättern
+#define CURSOR_RIGHT 5  // Man kann blättern
+#define CURSOR_MOVE_H 6 // Man kann verschieben
+#define CURSOR_MOVE_V 7 // Man kann verschieben
+
+// Modi für die Animationsroutine
+#define ANIMATION_MODE_ONCE 0
+#define ANIMATION_MODE_REPEAT 1
+#define ANIMATION_MODE_RANDOM 2
+#define ANIMATION_MODE_NEVER 3
+
+// Die verschiedenen Ambientes:
+#define AMBIENT_PEOPLE 0      // Das Gemurmel der Leute am Flughafen
+#define AMBIENT_JET_OUTSIDE 1 // Ein Jet fährt draußen vorbei
+#define AMBIENT_JET_FIELD 2   // Man ist draußen auf dem Airfield
+
+// Die Flags für die Raktenbauteile:
+#define ROCKET_BASE 1     // Die Standbasis
+#define ROCKET_TOWER 2    // Das Haltegerüst
+#define ROCKET_ARM 4      // Der Arm am Haltegerüst
+#define ROCKET_PART_ONE 7 // Der erste Teil
+
+#define ROCKET_AIRFRAME 8     // Der Rahmen
+#define ROCKET_WINGS 16       // Flügel
+#define ROCKET_CAPSULE 32     // Die Passagierkapsel
+#define ROCKET_PROP 64        // Seitliche Antriebe
+#define ROCKET_MAINPROP 128   // Hauptantrieb
+#define ROCKET_HECK 256       // Das Heck
+#define ROCKET_COCKPIT 512    // Die Steuerkanzel
+#define ROCKET_PART_TWO_A 127 // Der zweite Teil halb (für die Zeitungsmeldung)
+#define ROCKET_ALL 1023       // Die gesammte Rakete
+
+// Die Flags für die Stationsbauteile:
+#define STATION_RINGA 1    //
+#define STATION_RINGB 2    //
+#define STATION_RINGC 4    //
+#define STATION_PART_ONE 7 // Der erste Teil
+
+#define STATION_OXYGEN 8     //
+#define STATION_COM 16       //
+#define STATION_MAIN 32      //
+#define STATION_LIVING 64    //
+#define STATION_OFFICE 128   //
+#define STATION_PART_TWO 255 // Der zweite Teil halb (für die Zeitungsmeldung)
+
+#define STATION_POWER 256 //
+#define STATION_SOLAR 512 //
+#define STATION_ALL 1023  // Die gesammte Rakete
+
+// Die Statistik-Daten:
+#define STAT_ANZ 51 // Die Anzahl der überwachten Eigenschaften
+#define STAT_KONTO 0
+#define STAT_KREDIT 1
+#define STAT_FLUGZEUGE 2
+#define STAT_PASSAGIERE 3      // Die Summe der beförderten Passagiere
+#define STAT_PASSAGIERE_HOME 4 // davon die, die über den Heimatflughafen geflogen sind
+#define STAT_AKTIENKURS 5
+#define STAT_FLUEGE 6      // Flüge (egal welcher Art), die durchgeführt wurden
+#define STAT_AUFTRAEGE 7   // Gesammtanzahl der angenommen (nicht geflogenen!) Aufträge
+#define STAT_LMAUFTRAEGE 8 // und soviele waren davon LastMinute
+#define STAT_STRAFE 9
+#define STAT_FIRMENWERT 10
+#define STAT_ZUFR_PASSAGIERE 11
+#define STAT_UNZUFR_PASSAGIERE 12
+#define STAT_ZUFR_PERSONAL 13
+#define STAT_VERSPAETUNG 14
+#define STAT_UNFAELLE 15  // Soviele Unfälle gab's beim Spieler
+#define STAT_SABOTIERT 16 // Soviele Unfälle hat der Spieler in Auftrag gegeben
+#define STAT_MITARBEITER 17
+#define STAT_MISSIONSZIEL 18 // Soweit vom Missionsziel (in%) ist erreicht; Vorsicht! Kann größer als 100 sein!!!
+#define STAT_WARTUNG 19
+#define STAT_NIEDERLASSUNGEN 20
+#define STAT_ROUTEN 21
+#define STAT_GEHALT 22
+#define STAT_BEKANNTHEIT 23 //-1000=sehr unbeliebt, 0=unbekannt, 1000=bekannt & beliebt
+
+#define STAT_AKTIEN_ANZAHL 25 // Ausgegebene Aktien
+#define STAT_AKTIEN_SA 26     // Aktien an SA
+#define STAT_AKTIEN_FL 27     // Aktien an FL
+#define STAT_AKTIEN_PT 28     // Aktien an PT
+#define STAT_AKTIEN_HA 29     // Aktien an HA
+
+#define STAT_E_ROUTEN 30 // -- Die Einnahmen --
+#define STAT_E_AUFTRAEGE 31
+#define STAT_E_RABATT 32
+#define STAT_E_ZINS 33
+#define STAT_E_KREDIT 34
+#define STAT_E_FLUGZEUGE 35
+#define STAT_E_AKTIEN 36
+#define STAT_E_SONSTIGES 37 // Neue Aktien, Dividenden, Zinsen
+
+#define STAT_A_MIETEN 38 // -- Die Ausgaben --
+#define STAT_A_GEHAELTER STAT_GEHALT
+#define STAT_A_KEROSIN 39
+#define STAT_A_WARTUNG STAT_WARTUNG
+#define STAT_A_STRAFEN 40
+#define STAT_A_FLUGZEUGE 41
+#define STAT_A_ZINS 42
+#define STAT_A_KREDIT 43
+#define STAT_A_ESSEN 44
+#define STAT_A_EXPANSION 45 // Neue Niederlassung, Gate, Route, Tank oder Expansion des Flughafens
+#define STAT_A_SABOTAGE 46
+#define STAT_A_AKTIEN 47
+#define STAT_A_AGENTUREN 48 // Werbung, Security
+#define STAT_A_SONSTIGES 49 // Essen, Zinsen, Dividenden, Telefon ** +STRAFEN **
+
+#define STAT_FRACHTEN 50 // Gesammtanzahl der angenommen (nicht geflogenen!) Frachtaufträge
+
+#define STAT_MAX_GROUPS 3 // Anzahl der Gruppen
+#define STAT_MAX_ITEMS 30 // Anzahl der Einträge je Gruppe
+
+// Eröffnungen für die Dialoge:
+#define DIALOG_WERBUNG 1
+#define DIALOG_MUSEUM 2
+#define DIALOG_MUSEUM2 4
+#define DIALOG_NASA 8
+#define DIALOG_MAKLER 16
+#define DIALOG_RICK 32
+#define DIALOG_RICK_TODAY 64
+
+// Die Smileys für den Advisor:
+#define SMILEY_GREAT 0
+#define SMILEY_GOOD 1
+#define SMILEY_NEUTRAL 2
+#define SMILEY_BAD 3
+
+// Die Hinweise für den Spieler
+#define HINT_GAMESPEED 0
+#define HINT_FEIERABEND 1
+#define HINT_BUERO 2
+#define HINT_PERSONALBUERO 3
+#define HINT_ROUTEBOX 4
+#define HINT_DUTYFREE 5
+#define HINT_AIRTRAVEL 6
+#define HINT_LASTMINUTE 7
+#define HINT_MUSEUM 8
+#define HINT_KIOSK 9
+#define HINT_WERKSTATT 10
+#define HINT_FERNGLASS 11
+#define HINT_GLOBE 12
+
+#define HINT_RICKS 13
+#define HINT_WERBUNG 14
+#define HINT_AUFSICHT 15
+#define HINT_NASA 16
+#define HINT_FLUGZEUGMAKLER 17
+#define HINT_BANK 18
+#define HINT_ARABAIR 19
+
+#define HINT_RICK 20
+#define HINT_FRACHT 21
+
+#define USE_TRAVELHOLDING 0 // Gibt es die Holdinggesellschaft für die Reisebüros
+
+// Die Fahigkeiten des Computerspielers: Hiermit kann man abfragen, ob sie aktiviert sind:
+#define ROBOT_USE_SABOTAGE 1           // Sabotage betreiben
+#define ROBOT_USE_FRACHT 2             // Frachtaufträge annehmen
+#define ROBOT_USE_WERBUNG 3            // Werbung machen
+#define ROBOT_USE_AUFSICHT 4           // Die Korktafel in der Aufsicht regelmäßig nutzen (Niederlasstungen erwerben)
+#define ROBOT_USE_NASA 5               // Bei der Nasa vorbeischauen
+#define ROBOT_USE_NEVERGIVEROUTEUP 6   // Routen auch bei Verlust niemals aufgeben
+#define ROBOT_USE_ROUTES 7             // Routen verwenden
+#define ROBOT_USE_SUGGESTROUTES 8      // Routen bevorzugt verwenden (Routenmission)
+#define ROBOT_USE_FORCEROUTES 9        // Routen immer verwenden (Ohne-Aufträge Mission)
+#define ROBOT_USE_HARDWERBUNG 10       // Viel Geld für Werbung ausgeben?
+#define ROBOT_USE_SELLSHARES 11        // Computerspieler 2 kann schon frühzeitig Aktien verkaufen (nur wirksam bei PT)
+#define ROBOT_USE_BUYOWNSHARES 12      // Computerspieler kann eigene Aktien zurückkaufen
+#define ROBOT_USE_REBUYSHARES 13       // Teil der eigenen Aktien nach Emission zurückkaufen (SA, FL, PT sowieso immer)
+#define ROBOT_USE_TUTORIALLIMIT 14     // Zahl der Aufträge anhand des Tutoriallimits begrenzen
+#define ROBOT_USE_ROUTEMISSION 15      // Levelziel: bestimmte Routen
+#define ROBOT_USE_MUCHWERBUNG 16       // Der Werbung einen hohen Stellenwert einräumen? (z.B. für Image-Mission)
+#define ROBOT_USE_BONUS_X2 17          // Doppelter Bonus für Computergegner in diesem Level?
+#define ROBOT_USE_BONUS_X4 18          // Vierfacher Bonus für Computergegner in diesem Level?
+#define ROBOT_USE_BONUS_X8 19          // Achtfacher Bonus für Computergegner in diesem Level?
+#define ROBOT_USE_ROUTEBOX 20          // Ist da ein Routenkasten an der Wand
+#define ROBOT_USE_ABROAD 21            // Auch mal im Ausland anrufen
+#define ROBOT_USE_MUCH_SABOTAGE 22     // Etwas mehr Sabotage betreiben
+#define ROBOT_USE_PAYBACK_CREDIT 23    // Spielziel: Kredit zurückzahlen
+#define ROBOT_USE_MUCH_FRACHT 24       // Frachtaufträge sind wichtig
+#define ROBOT_USE_FREE_FRACHT 25       // Frachtaufträge ohne Gewinn sind sehr attraktiv
+#define ROBOT_USE_RUN_FRACHT 26        // Spieler rennt morgens zu Fracht-Aufträgen
+#define ROBOT_USE_LUXERY 27            // Robots setzen auf Luxus
+#define ROBOT_USE_IMAGEBONUS 29        // Robots erhälten täglich einen Imagebonus
+#define ROBOT_USE_GOODPLANES 30        // Robots reparieren immer alles und sofort
+#define ROBOT_USE_REPAIRPLANES 31      // Flugzeug ist kaputt und muß vorsichtig repariert werden
+#define ROBOT_USE_HIGHSHAREPRICE 32    // Robots verwenden hohen Aktienzielkurs (FL immer)
+#define ROBOT_USE_WORKQUICK 33         // Robots sind in den Räumen sehr schnell fertig
+#define ROBOT_USE_GROSSESKONTO 34      // Robots sparen viel auf dem Konto an
+#define ROBOT_USE_EMITMUCHSHARES 35    // Robots geben Aktien aus wann immer sie können
+#define ROBOT_USE_WORKVERYQUICK 36     // Robots sind in den Räumen sehr sehr schnell fertig
+#define ROBOT_USE_ALLRUN 37            // Alle Robots rennen immer
+#define ROBOT_USE_DONTBUYANYSHARES 38  // Robots kaufen nie Aktien
+#define ROBOT_USE_MAXKREDIT 39         // Immer maximal Kredit aufnehmen
+#define ROBOT_USE_MAX4PLANES 40        // Nicht mehr als 4 Flugzeuge kaufen
+#define ROBOT_USE_MAX5PLANES 41        // Nicht mehr als 5 Flugzeuge kaufen
+#define ROBOT_USE_MAX10PLANES 42       // Nicht mehr als 10 Flugzeuge kaufen
+#define ROBOT_USE_NOCHITCHAT 43        // Keine Plauderei am Kiosk, bei Rick und so
+#define ROBOT_USE_OFTENMECH 44         // Mechanikerbesuch statt Plauderei am Kiosk, bei Rick und so
+#define ROBOT_USE_SHORTFLIGHTS 45      // Kurze Flüge bevorzugen
+#define ROBOT_USE_EXTREME_SABOTAGE 46  // Sehr viel mehr Sabotage betreiben
+#define ROBOT_USE_SECURTY_OFFICE 47    // Das neue SecurityOffice nutzen
+#define ROBOT_USE_MAKLER 48            // In diesem Level den Flugzeugmakler nutzen
+#define ROBOT_USE_PETROLAIR 49         // Die Kerosin-Abteilung nutzen?
+#define ROBOT_USE_MAX20PERCENT 50      // Darf maximal 20% der eigenen Aktien besitzen
+#define ROBOT_USE_TANKS 51             // Spieler verwendet die Tanks um günstig Kerosin zu horten
+#define ROBOT_USE_DESIGNER 52          // Spieler verwendet Flugzeugeditor
+#define ROBOT_USE_DESIGNER_BUY 53      // Spieler verwendet Flugzeugeditor und kauft nur dort Flugzeuge
+#define ROBOT_USE_BONUS 54             // Spieler bekomment Bonus-Einkommen für Aufträge
+#define ROBOT_USE_ROUTE_BONUS 55       // Routen haben 25% mehr Passagiere
+#define ROBOT_USE_FAKE_PERSONAL 56     // Spieler emuliert nur Personal
+#define ROBOT_USE_NO_FINE 57           // Spieler erhält keine Strafen
+#define ROBOT_USE_NO_CHECK_FLIGHT 58   // Aufträge des Spielers werden nicht geprüft (korrekter Tag / genügend Sitzplätze)
+#define ROBOT_USE_NO_CHECK_FFLIGHT 59  // Frachtaufträge des Spielers werden nicht geprüft (korrekter Tag / Tonnen offen)
+#define ROBOT_USE_WORKQUICK_2 60       // Extra Geschwindigkeitsbonus für (PT)
+#define ROBOT_USE_EXTRA_SABOTAGE 61    // Öfters zum Saboteur (SA)
+#define ROBOT_USE_SABO_AFFORD_FINE 62  // Ignoriert mögliche Strafe beim Sabotieren, wenn genügend Geld (FL)
+#define ROBOT_USE_MILD_SABOTAGE 63     // Begrenzt stärke der Sabotage (PT)
+#define ROBOT_USE_MILDER_SABOTAGE 64   // Begrenzt stärke der Sabotage noch mehr (SA)
+#define ROBOT_USE_EXTRA_BANK 65        // Öfters zur Bank (FL)
+#define ROBOT_USE_MORE_PLANES 66       // Kauft aggressiver neue Flugzeuge (PT)
+#define ROBOT_USE_MORE_PLANES_2 67     // Kauft aggressiver neue Flugzeuge (SA)
+#define ROBOT_USE_MUCH_FRACHT_BONUS 68 // Nimmt fast jeden Frachtauftrag (PT)
+#define ROBOT_USE_END_STRIKE_RAND 69   // Strike kann zufällig beendet werden (Cheat)
+#define ROBOT_USE_ALT_KREDIT 70        // Alternative Kredit-Strategie (FL)
+#define ROBOT_USE_EAGER_SELLSHARES 71  // Verkauft schon früher Aktien (FL)
+#define ROBOT_USE_BARELY_REPAIR 72     // Repariert Flugzeuge nur auf 70% (HA)
+#define ROBOT_USE_UPGRADE_KOMFORT 73   // Kauft Komfort-Upgrade bei gebrauchten Flugzeugen (SA)
+#define ROBOT_USE_UPGRADE_TECH 74      // Kauft Tech-Upgrade bei gebrauchten Flugzeugen (FL)
+#define ROBOT_USE_BUY_MORE_ABROAD 75   // Kauft mehr Niederlassungen (SA)
+#define ROBOT_ALWAYS_BUY_GATES 76      // Bietet immer auf Gates (SA)
+
+// Die Netzwerk-Medien
+#define NET_MEDIUM_UNKNOWN 0
+#define NET_MEDIUM_SERIAL 1
+#define NET_MEDIUM_MODEM 2
+#define NET_MEDIUM_TCPIP 3
+#define NET_MEDIUM_IPX 4
+#define NET_MEDIUM_SIMTCPIP 5
+
+#define ATKEY_CONTROL KMOD_CTRL
+#define ATKEY_SHIFT KMOD_SHIFT
+#define ATKEY_ALT KMOD_ALT
+#define ATKEY_MENU KMOD_GUI
+#define ATKEY_RETURN SDLK_RETURN
+#define ATKEY_RETURN2 SDLK_KP_ENTER
+#define ATKEY_ESCAPE SDLK_ESCAPE
+#define ATKEY_BACK SDLK_BACKSPACE
+#define ATKEY_TAB SDLK_TAB
+#define ATKEY_PAUSE SDLK_PAUSE
+#define ATKEY_SCROLL SDLK_SCROLLLOCK
+#define ATKEY_SPACE SDLK_SPACE
+#define ATKEY_UP SDLK_UP
+#define ATKEY_DOWN SDLK_DOWN
+#define ATKEY_LEFT SDLK_LEFT
+#define ATKEY_RIGHT SDLK_RIGHT
+#define ATKEY_PRIOR SDLK_PAGEUP
+#define ATKEY_NEXT SDLK_PAGEDOWN
+#define ATKEY_INSERT SDLK_INSERT
+#define ATKEY_DELETE SDLK_DELETE
+#define ATKEY_F1 SDLK_F1
+#define ATKEY_F2 SDLK_F2
+#define ATKEY_F3 SDLK_F3
+#define ATKEY_F4 SDLK_F4
+#define ATKEY_F5 SDLK_F5
+#define ATKEY_F6 SDLK_F6
+#define ATKEY_F7 SDLK_F7
+#define ATKEY_F8 SDLK_F8
+#define ATKEY_F9 SDLK_F9
+#define ATKEY_F10 SDLK_F10
+#define ATKEY_F11 SDLK_F11
+#define ATKEY_F12 SDLK_F12
+
+#ifndef XWIN32   /* TODO */
+#define WM_MOUSEMOVE 0x0200
+#define WM_LBUTTONDOWN 0x0201
+#define WM_LBUTTONUP 0x0202
+#define WM_LBUTTONDBLCLK 0x0203
+#define WM_RBUTTONDOWN 0x0204
+#define WM_RBUTTONUP 0x0205
+#define WM_RBUTTONDBLCLK 0x0206
+#define WM_MBUTTONDOWN 0x0207
+#define WM_MBUTTONUP 0x0208
+#define WM_MBUTTONDBLCLK 0x0209
+
+#define RGB(r, g, b) ((COLORREF)(((BYTE)(r) | ((WORD)((BYTE)(g)) << 8)) | (((DWORD)(BYTE)(b)) << 16)))
+#define GetRValue(rgb) ((unsigned char)((rgb) & 0xFF))
+#define GetGValue(rgb) ((unsigned char)(((rgb) >> 8) & 0xFF))
+#define GetBValue(rgb) ((unsigned char)(((rgb) >> 16) & 0xFF))
+#define stricmp strcasecmp
+#define strnicmp strncasecmp
+
+#define FALSE 0
+#define TRUE 1
+
+#define HTNOWHERE 0
+#define HTCLIENT 1
+
+#endif
+
+#endif // DEFINES_H_
diff --git a/ker.cpp b/ker.cpp
new file mode 100644
index 0000000..ce516e2
--- /dev/null
+++ b/ker.cpp
@@ -0,0 +1,106 @@
+#include <cmath>
+#include <iostream>
+#include <utility>
+
+using SLONG = long int;
+using DOUBLE = double;
+
+struct Player {
+    SLONG Tank;
+    SLONG TankInhalt;
+    DOUBLE KerosinQuali;
+};
+Player qPlayer;
+
+DOUBLE HoleKerosinPreis(int type) {
+    DOUBLE preis = 337;
+    if (type == 0) {
+        return preis * 2;
+    }
+    if (type == 1) {
+        return preis;
+    }
+    if (type == 2) {
+        return preis / 2;
+    }
+    return 0;
+}
+
+std::pair<SLONG, SLONG> kerosineQualiOptimization(SLONG moneyAvailable) {
+    DOUBLE qualiZiel = 4.0 / 3.0;
+    DOUBLE qualiStart = qPlayer.KerosinQuali;
+    DOUBLE amountGood = 0;
+    DOUBLE amountBad = 0;
+    DOUBLE priceGood = HoleKerosinPreis(1);
+    DOUBLE priceBad = HoleKerosinPreis(2);
+    DOUBLE tankContent = qPlayer.TankInhalt;
+    DOUBLE tankMax = qPlayer.Tank;
+
+    // Definitions:
+    // aG := amountGood, aB := amountBad, mA := moneyAvailable, pG := priceGood, pB := priceBaD, T := qPlayer.Tank, Ti := qPlayer.TankInhalt, qS := qualiStart,
+    // qZ := qualiZiel Given are the following two equations: I: aG*pG + aB*pB = mA    (spend all money for either good are bad kerosine) II: qZ = (Ti*qS + aB*2
+    // + aG) / (Ti + aB + aG)   (new quality qZ depends on amounts bought) Solve I for aG: aG = (mA - aB*pB) / pG Solve II for aB: qZ*(Ti + aB + aG) = Ti*qS +
+    // aB*2 + aG; qZ*Ti + qZ*(aB + aG) = Ti*qS + aB*2 + aG; qZ*Ti - Ti*qS = aB*2 + aG - qZ*(aB + aG); Ti*(qZ - qS) = aB*(2 - qZ) + aG*(1 - qZ); Insert I in II
+    // to eliminate aG Ti*(qZ - qS) = aB*(2 - qZ) + ((mA - aB*pB) / pG)*(1 - qZ); Ti*(qZ - qS) = aB*(2 - qZ) + mA*(1 - qZ) / pG - aB*pB*(1 - qZ) / pG; Ti*(qZ -
+    // qS) - mA*(1 - qZ) / pG = aB*((2 - qZ) - pB*(1 - qZ) / pG); (Ti*(qZ - qS) - mA*(1 - qZ) / pG) / ((2 - qZ) - pB*(1 - qZ) / pG) = aB;
+
+    DOUBLE nominator = (tankContent * (qualiZiel - qualiStart) - moneyAvailable * (1 - qualiZiel) / priceGood);
+    DOUBLE denominator = ((2 - qualiZiel) - priceBad * (1 - qualiZiel) / priceGood);
+
+    // Limit:
+    amountBad = std::max(0.0, nominator / denominator);
+    amountGood = (moneyAvailable - amountBad * priceBad) / priceGood;
+    if (amountGood < 0) {
+        amountGood = 0;
+        amountBad = moneyAvailable / priceBad;
+    }
+
+    // Round:
+    std::pair<SLONG, SLONG> res;
+    res.first = static_cast<SLONG>(std::floor(amountGood));
+    res.second = static_cast<SLONG>(std::floor(amountBad));
+
+    // we have more than enough money to fill the tank, calculate again using this for equation I:
+    // I: aG = (T - Ti - aB)  (cannot exceed tank capacity)
+    // Insert I in II
+    // Ti*(qZ - qS) = aB*(2 - qZ) + (T - Ti - aB)*(1 - qZ);
+    // Ti*(qZ - qS) = aB*(2 - qZ) + (T - Ti)*(1 - qZ) - aB*(1 - qZ);
+    // Ti*(qZ - qS) - (T - Ti)*(1 - qZ) = aB*(2 - qZ) - aB*(1 - qZ);
+    // Ti*(qZ - qS) - (T - Ti)*(1 - qZ) = aB*((2 - qZ) - (1 - qZ));
+    // (Ti*(qZ - qS) - (T - Ti)*(1 - qZ)) / ((2 - qZ) - (1 - qZ)) = aB;
+    if (res.first + res.second + tankContent > tankMax) {
+        DOUBLE nominator = (tankContent * (qualiZiel - qualiStart) - (tankMax - tankContent) * (1 - qualiZiel));
+        DOUBLE denominator = ((2 - qualiZiel) - (1 - qualiZiel));
+
+        // Limit:
+        amountBad = std::min(tankMax - tankContent, std::max(0.0, nominator / denominator));
+        amountGood = (tankMax - tankContent - amountBad);
+
+        // Round:
+        res.first = static_cast<SLONG>(std::floor(amountGood));
+        res.second = static_cast<SLONG>(std::floor(amountBad));
+    }
+
+    return res;
+}
+
+int main(void) {
+    for (int i = 1; i <= 30; i++) {
+        qPlayer.Tank = 1000;
+        qPlayer.TankInhalt = 210;
+        qPlayer.KerosinQuali = 1.6;
+
+        SLONG money = 10000 * i;
+        auto res = kerosineQualiOptimization(money);
+        std::cout << "Good: " << res.first << ", bad: " << res.second;
+
+        auto InhaltAlt = qPlayer.TankInhalt;
+        qPlayer.TankInhalt += res.first + res.second;
+        qPlayer.KerosinQuali = (InhaltAlt * qPlayer.KerosinQuali + res.second * 2 + res.first) / (qPlayer.TankInhalt);
+        money -= HoleKerosinPreis(1) * res.first;
+        money -= HoleKerosinPreis(2) * res.second;
+
+        std::cout << " (Fuellstand: " << (DOUBLE)qPlayer.TankInhalt / qPlayer.Tank << ", Quali: " << qPlayer.KerosinQuali << ", Geld: " << money << ")"
+                  << std::endl;
+    }
+}
diff --git a/main.cpp b/main.cpp
new file mode 100644
index 0000000..8e0e35d
--- /dev/null
+++ b/main.cpp
@@ -0,0 +1,13 @@
+#include "BotHelper.h"
+#include "BotPlaner.h"
+#include "compat_global.h"
+
+
+#include "compat_misc.h"
+
+int main(int argc, char *argv[]) {
+    
+    Init();
+    auto &qPlayer = Sim.Players.Players[0];
+    return 0;
+}
\ No newline at end of file

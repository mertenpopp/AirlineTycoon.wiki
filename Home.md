#include "BotHelper.h"

#include "BotPlaner.h"
#include "compat_global.h"

#include <iostream>
#include <sstream>
#include <unordered_map>

// Öffnungszeiten:
extern SLONG timeDutyOpen;
extern SLONG timeDutyClose;
extern SLONG timeArabOpen;
extern SLONG timeLastClose;
extern SLONG timeMuseOpen;
extern SLONG timeReisClose;
extern SLONG timeMaklClose;
extern SLONG timeWerbOpen;

// #define PRINT_OVERALL 1

static void setColorForFlightJob(SLONG objectType) {
    std::cout << "\e[1;";
    if (objectType == 1) {
        std::cout << "34";
    } else if (objectType == 2) {
        std::cout << "32";
    } else if (objectType == 4) {
        std::cout << "33";
    } else {
        std::cout << "35";
    }
    std::cout << "m";
}

static void resetColor() { std::cout << "\e[m"; }

namespace Helper {

CString getWeekday(UWORD date) { return StandardTexte.GetS(TOKEN_SCHED, 3010 + (date + Sim.StartWeekday) % 7); }
CString getWeekday(const PlaneTime &time) { return StandardTexte.GetS(TOKEN_SCHED, 3010 + (time.getDate() + Sim.StartWeekday) % 7); }

void printJob(const CAuftrag &qAuftrag) {
    CString strDate = (qAuftrag.Date == qAuftrag.BisDate) ? getWeekday(qAuftrag.Date) : (bprintf("until %s", (LPCTSTR)getWeekday(qAuftrag.BisDate)));
    CString strDist(Einheiten[EINH_KM].bString(Cities.CalcDistance(qAuftrag.VonCity, qAuftrag.NachCity) / 1000));
    CString strPraemie(Insert1000erDots(qAuftrag.Praemie));
    CString strStrafe(Insert1000erDots(qAuftrag.Strafe));
    hprintf("%s -> %s (%u) (%s, %s, %s $ / %s $)", (LPCTSTR)Cities[qAuftrag.VonCity].Name, (LPCTSTR)Cities[qAuftrag.NachCity].Name, qAuftrag.Personen,
            (LPCTSTR)strDist, (LPCTSTR)strDate, (LPCTSTR)strPraemie, (LPCTSTR)strStrafe);
}

void printRoute(const CRoute &qRoute) {
    CString strDist(Einheiten[EINH_KM].bString(Cities.CalcDistance(qRoute.VonCity, qRoute.NachCity) / 1000));
    hprintf("%s -> %s (Bedarf: %ld, Faktor: %f, %s)", (LPCTSTR)Cities[qRoute.VonCity].Name, (LPCTSTR)Cities[qRoute.NachCity].Name, qRoute.Bedarf, qRoute.Faktor,
            (LPCTSTR)strDist);
}

void printFreight(const CFracht &qAuftrag) {
    CString strDate = (qAuftrag.Date == qAuftrag.BisDate) ? getWeekday(qAuftrag.Date) : (bprintf("until %s", (LPCTSTR)getWeekday(qAuftrag.BisDate)));
    CString strDist(Einheiten[EINH_KM].bString(Cities.CalcDistance(qAuftrag.VonCity, qAuftrag.NachCity) / 1000));
    CString strPraemie(Insert1000erDots(qAuftrag.Praemie));
    CString strStrafe(Insert1000erDots(qAuftrag.Strafe));
    hprintf("%s -> %s (%ld tons total, %ld left, %ld open) (%s, %s, %s $ / %s $)", (LPCTSTR)Cities[qAuftrag.VonCity].Name,
            (LPCTSTR)Cities[qAuftrag.NachCity].Name, qAuftrag.Tons, qAuftrag.TonsLeft, qAuftrag.TonsOpen, (LPCTSTR)strDist, (LPCTSTR)strDate,
            (LPCTSTR)strPraemie, (LPCTSTR)strStrafe);
}

std::string getRouteName(const CRoute &qRoute) { return {bprintf("%s -> %s", (LPCTSTR)Cities[qRoute.VonCity].Name, (LPCTSTR)Cities[qRoute.NachCity].Name)}; }

std::string getJobName(const CAuftrag &qAuftrag) {
    return {bprintf("%s -> %s", (LPCTSTR)Cities[qAuftrag.VonCity].Name, (LPCTSTR)Cities[qAuftrag.NachCity].Name)};
}

std::string getFreightName(const CFracht &qAuftrag) {
    return {bprintf("%s -> %s", (LPCTSTR)Cities[qAuftrag.VonCity].Name, (LPCTSTR)Cities[qAuftrag.NachCity].Name)};
}

void printFPE(const CFlugplanEintrag &qFPE) {
    CString strInfo = bprintf("%s -> %s (%s %ld -> %s %ld)", (LPCTSTR)Cities[qFPE.VonCity].Kuerzel, (LPCTSTR)Cities[qFPE.NachCity].Kuerzel,
                              (LPCTSTR)getWeekday(qFPE.Startdate), qFPE.Startzeit, (LPCTSTR)getWeekday(qFPE.Landedate), qFPE.Landezeit);

    CString strType = "Auto   ";
    if (qFPE.ObjectType == 1) {
        strType = "Route  ";
    } else if (qFPE.ObjectType == 2) {
        strType = "Auftrag";
    } else if (qFPE.ObjectType == 4) {
        strType = "Fracht ";
    }
    CString strDist(Einheiten[EINH_KM].bString(Cities.CalcDistance(qFPE.VonCity, qFPE.NachCity) / 1000));
    hprintf("%s: %s (%u, %s)", (LPCTSTR)strType, (LPCTSTR)strInfo, qFPE.Passagiere, (LPCTSTR)strDist);
}

const CFlugplanEintrag *getLastFlight(const CPlane &qPlane) {
    const auto &qFlightPlan = qPlane.Flugplan.Flug;
    for (SLONG c = qFlightPlan.AnzEntries() - 1; c >= 0; c--) {
        auto *qFPE = &qFlightPlan[c];
        if (qFPE->ObjectType <= 0) {
            continue;
        }
        return qFPE;
    }
    return nullptr;
}

const CFlugplanEintrag *getLastFlightNotAfter(const CPlane &qPlane, PlaneTime ignoreFrom) {
    const auto &qFlightPlan = qPlane.Flugplan.Flug;
    for (SLONG c = qFlightPlan.AnzEntries() - 1; c >= 0; c--) {
        auto *qFPE = &qFlightPlan[c];
        if (qFPE->ObjectType <= 0) {
            continue;
        }
        if (PlaneTime{qFPE->Startdate, qFPE->Startzeit} >= ignoreFrom) {
            continue;
        }
        return qFPE;
    }
    return nullptr;
}

std::pair<PlaneTime, int> getPlaneAvailableTimeLoc(const CPlane &qPlane, std::optional<PlaneTime> ignoreFrom, std::optional<PlaneTime> earliest) {
    std::pair<PlaneTime, int> res{};
    res.second = qPlane.Flugplan.StartCity;

    const CFlugplanEintrag *qFPE = ignoreFrom.has_value() ? getLastFlightNotAfter(qPlane, ignoreFrom.value()) : getLastFlight(qPlane);
    if (qFPE != nullptr) {
        res.first = {qFPE->Landedate, qFPE->Landezeit + kDurationExtra};
        res.second = qFPE->NachCity;
    }
    PlaneTime currentTime{Sim.Date, Sim.GetHour() + kAvailTimeExtra};
    if (earliest.has_value() && earliest.value() > currentTime) {
        currentTime = earliest.value();
    }
    if (currentTime > res.first) {
        res.first = currentTime;
    }
    return res;
}

SLONG checkPlaneSchedule(const PLAYER &qPlayer, SLONG planeId, bool printOnErrorOnly) {
    if (qPlayer.Planes.IsInAlbum(planeId) == 0) {
        return 0;
    }
    auto &qPlane = qPlayer.Planes[planeId];
    std::unordered_map<SLONG, CString> assignedJobs;
    std::unordered_map<SLONG, FreightInfo> freightTons;
    return _checkPlaneSchedule(qPlayer, qPlane, assignedJobs, freightTons, printOnErrorOnly);
}

SLONG checkPlaneSchedule(const PLAYER &qPlayer, const CPlane &qPlane, bool printOnErrorOnly) {
    std::unordered_map<SLONG, CString> assignedJobs;
    std::unordered_map<SLONG, FreightInfo> freightTons;
    return _checkPlaneSchedule(qPlayer, qPlane, assignedJobs, freightTons, printOnErrorOnly);
}

SLONG _checkPlaneSchedule(const PLAYER &qPlayer, const CPlane &qPlane, std::unordered_map<SLONG, CString> &assignedJobs,
                          std::unordered_map<SLONG, FreightInfo>& freightTons, bool printOnErrorOnly) {
    SLONG nIncorrect = 0;
    auto nIncorredOld = nIncorrect;

    auto &qFlightPlan = qPlane.Flugplan.Flug;
    for (SLONG d = 0; d < qFlightPlan.AnzEntries(); d++) {
        const auto &qFPE = qFlightPlan[d];
        if (qFPE.ObjectType == 0) {
            continue;
        }

        auto id = qFPE.ObjectId;

        /* check duration */
        PlaneTime time{qFPE.Startdate, qFPE.Startzeit};
        time += Cities.CalcFlugdauer(qFPE.VonCity, qFPE.NachCity, qPlane.ptGeschwindigkeit);
        if ((qFPE.Landedate != time.getDate()) || (qFPE.Landezeit != time.getHour())) {
            redprintf("Helper::checkPlaneSchedule(): CFlugplanEintrag has invalid landing time: %s %ld, should be %s %ld", (LPCTSTR)getWeekday(qFPE.Landedate),
                      qFPE.Landezeit, (LPCTSTR)getWeekday(time.getDate()), time.getHour());
            printFPE(qFPE);
        }

        /* check overlap */
        if (d > 0) {
            if (qFPE.Startdate < qFlightPlan[d - 1].Landedate ||
                (qFPE.Startdate == qFlightPlan[d - 1].Landedate && qFPE.Startzeit < qFlightPlan[d - 1].Landezeit)) {
                nIncorrect++;
                redprintf("Helper::checkPlaneSchedule(): Job (%s -> %s) on plane %s overlaps with previous job (%s -> %s)",
                          (LPCTSTR)Cities[qFPE.VonCity].Kuerzel, (LPCTSTR)Cities[qFPE.NachCity].Kuerzel, (LPCTSTR)qPlane.Name,
                          (LPCTSTR)Cities[qFlightPlan[d - 1].VonCity].Kuerzel, (LPCTSTR)Cities[qFlightPlan[d - 1].NachCity].Kuerzel);
            }
            if (qFPE.VonCity != qFlightPlan[d - 1].NachCity) {
                nIncorrect++;
                redprintf(
                    "Helper::checkPlaneSchedule(): Start location of job (%s -> %s) on plane %s does not matching landing location of previous job (%s -> %s)",
                    (LPCTSTR)Cities[qFPE.VonCity].Kuerzel, (LPCTSTR)Cities[qFPE.NachCity].Kuerzel, (LPCTSTR)qPlane.Name,
                    (LPCTSTR)Cities[qFlightPlan[d - 1].VonCity].Kuerzel, (LPCTSTR)Cities[qFlightPlan[d - 1].NachCity].Kuerzel);
            }
        }

        /* check route jobs */
        if (qFPE.ObjectType == 1) {
            auto &qAuftrag = Routen[id];

            if (qFPE.VonCity != qAuftrag.VonCity || qFPE.NachCity != qAuftrag.NachCity) {
                nIncorrect++;
                redprintf("Helper::checkPlaneSchedule(): CFlugplanEintrag does not match CRoute for job (%s)", getRouteName(qAuftrag).c_str());
                printRoute(qAuftrag);
                printFPE(qFPE);
            }

            if (qFPE.Okay != 0) {
                nIncorrect++;
                redprintf("Helper::checkPlaneSchedule(): Route (%s) for plane %s is not scheduled correctly", getRouteName(qAuftrag).c_str(),
                          (LPCTSTR)qPlane.Name);
            }

            if (qPlane.ptReichweite * 1000 < Cities.CalcDistance(qAuftrag.VonCity, qAuftrag.NachCity)) {
                nIncorrect++;
                redprintf("Helper::checkPlaneSchedule(): Route (%s) exceeds range for plane %s", getRouteName(qAuftrag).c_str(), (LPCTSTR)qPlane.Name);
            }
        }

        /* check flight jobs */
        if (qFPE.ObjectType == 2) {
            auto &qAuftrag = qPlayer.Auftraege[id];

            if (assignedJobs.find(id) != assignedJobs.end()) {
                nIncorrect++;
                redprintf("Helper::checkPlaneSchedule(): Job (%s) for plane %s is also scheduled for plane %s", getJobName(qAuftrag).c_str(),
                          (LPCTSTR)qPlane.Name, (LPCTSTR)assignedJobs[id]);
                printJob(qAuftrag);
                printFPE(qFPE);
            }
            assignedJobs[id] = qPlane.Name;

            if (qFPE.VonCity != qAuftrag.VonCity || qFPE.NachCity != qAuftrag.NachCity) {
                nIncorrect++;
                redprintf("Helper::checkPlaneSchedule(): CFlugplanEintrag start/destination does not match CAuftrag for job (%s)",
                          getJobName(qAuftrag).c_str());
                printJob(qAuftrag);
                printFPE(qFPE);
            }

            if ((qFPE.Passagiere + qFPE.PassagiereFC) != qAuftrag.Personen) {
                nIncorrect++;
                redprintf("Helper::checkPlaneSchedule(): CFlugplanEintrag passenger count does not match CAuftrag for job (%s)", getJobName(qAuftrag).c_str());
                printJob(qAuftrag);
                printFPE(qFPE);
            }

            if (qFPE.Okay != 0) {
                nIncorrect++;
                redprintf("Helper::checkPlaneSchedule(): Job (%s) for plane %s is not scheduled correctly", getJobName(qAuftrag).c_str(), (LPCTSTR)qPlane.Name);
            }

            if (qPlane.ptReichweite * 1000 < Cities.CalcDistance(qAuftrag.VonCity, qAuftrag.NachCity)) {
                nIncorrect++;
                redprintf("Helper::checkPlaneSchedule(): Job (%s) exceeds range for plane %s", getJobName(qAuftrag).c_str(), (LPCTSTR)qPlane.Name);
            }

            if (qFPE.Startdate < qAuftrag.Date) {
                nIncorrect++;
                redprintf("Helper::checkPlaneSchedule(): Job (%s) starts too early (%s instead of %s) for plane %s", getJobName(qAuftrag).c_str(),
                          (LPCTSTR)getWeekday(qFPE.Startdate), (LPCTSTR)getWeekday(qAuftrag.Date), (LPCTSTR)qPlane.Name);
            }

            if (qFPE.Startdate > qAuftrag.BisDate) {
                nIncorrect++;
                redprintf("Helper::checkPlaneSchedule(): Job (%s) starts too late (%s instead of %s) for plane %s", getJobName(qAuftrag).c_str(),
                          (LPCTSTR)getWeekday(qFPE.Startdate), (LPCTSTR)getWeekday(qAuftrag.BisDate), (LPCTSTR)qPlane.Name);
            }

            if (qPlane.ptPassagiere < SLONG(qAuftrag.Personen)) {
                nIncorrect++;
                redprintf("Helper::checkPlaneSchedule(): Job (%s) exceeds number of seats for plane %s", getJobName(qAuftrag).c_str(), (LPCTSTR)qPlane.Name);
            }
        }

        /* check freight jobs */
        if (qFPE.ObjectType == 4) {
            auto &qAuftrag = qPlayer.Frachten[id];

            if (freightTons.find(id) == freightTons.end()) {
                freightTons[id].tonsOpen = qAuftrag.Tons;
            }
            SLONG tons = qPlane.ptPassagiere / 10;
            freightTons[id].planeNames.push_back(qPlane.Name);
            freightTons[id].tonsPerPlane.push_back(tons);
            freightTons[id].tonsOpen -= tons;
            freightTons[id].smallestDecrement = std::min(freightTons[id].smallestDecrement, tons);

            if (qFPE.VonCity != qAuftrag.VonCity || qFPE.NachCity != qAuftrag.NachCity) {
                nIncorrect++;
                redprintf("Helper::checkPlaneSchedule(): CFlugplanEintrag does not match CFracht for job (%s)", getFreightName(qAuftrag).c_str());
                printFreight(qAuftrag);
                printFPE(qFPE);
            }

            if (qFPE.Okay != 0) {
                nIncorrect++;
                redprintf("Helper::checkPlaneSchedule(): Freight job (%s) for plane %s is not scheduled correctly", getFreightName(qAuftrag).c_str(),
                          (LPCTSTR)qPlane.Name);
            }

            if (qPlane.ptReichweite * 1000 < Cities.CalcDistance(qAuftrag.VonCity, qAuftrag.NachCity)) {
                nIncorrect++;
                redprintf("Helper::checkPlaneSchedule(): Freight job (%s) exceeds range for plane %s", getFreightName(qAuftrag).c_str(), (LPCTSTR)qPlane.Name);
            }

            if (qFPE.Startdate < qAuftrag.Date) {
                nIncorrect++;
                redprintf("Helper::checkPlaneSchedule(): Freight job (%s) starts too early (%s instead of %s) for plane %s", getFreightName(qAuftrag).c_str(),
                          (LPCTSTR)getWeekday(qFPE.Startdate), (LPCTSTR)getWeekday(qAuftrag.Date), (LPCTSTR)qPlane.Name);
            }

            if (qFPE.Startdate > qAuftrag.BisDate) {
                nIncorrect++;
                redprintf("Helper::checkPlaneSchedule(): Freight job (%s) starts too late (%s instead of %s) for plane %s", getFreightName(qAuftrag).c_str(),
                          (LPCTSTR)getWeekday(qFPE.Startdate), (LPCTSTR)getWeekday(qAuftrag.BisDate), (LPCTSTR)qPlane.Name);
            }
        }
    }

    if ((nIncorrect > nIncorredOld) || !printOnErrorOnly) {
        printFlightJobs(qPlayer, qPlane);
    }
    return nIncorrect;
}

void printFlightJobs(const PLAYER &qPlayer, SLONG planeId) {
    if (qPlayer.Planes.IsInAlbum(planeId) == 0) {
        return;
    }
    auto &qPlane = qPlayer.Planes[planeId];
    printFlightJobs(qPlayer, qPlane);
}

void printFlightJobs(const PLAYER &qPlayer, const CPlane &qPlane) {
    auto &qFlightPlan = qPlane.Flugplan.Flug;

    hprintf("Helper::printFlightJobs(): Schedule for plane %s:", (LPCTSTR)qPlane.Name);

    /* print job list */
    for (SLONG d = 0; d < qFlightPlan.AnzEntries(); d++) {
        auto objectType = qFlightPlan[d].ObjectType;
        if (objectType == 0) {
            continue;
        }
        setColorForFlightJob(objectType);
        printf("%c> ", 'A' + (d % 26));
        printFPE(qFlightPlan[d]);
        if (objectType == 1) {
            printf("%c>          ", 'A' + (d % 26));
            printRoute(Routen[qFlightPlan[d].ObjectId]);
        } else if (objectType == 2) {
            printf("%c>          ", 'A' + (d % 26));
            printJob(qPlayer.Auftraege[qFlightPlan[d].ObjectId]);
        } else if (objectType == 4) {
            printf("%c>          ", 'A' + (d % 26));
            printFreight(qPlayer.Frachten[qFlightPlan[d].ObjectId]);
        }
        resetColor();
    }

    /* render schedule to ASCII */
    SLONG idx = 0;
    for (SLONG day = Sim.Date; day < Sim.Date + 7; day++) {
        for (SLONG i = 0; i < 24; i++) {
            while ((idx < qFlightPlan.AnzEntries()) && (qFlightPlan[idx].ObjectType == 0 || qFlightPlan[idx].Landedate < day ||
                                                        (qFlightPlan[idx].Landedate == day && qFlightPlan[idx].Landezeit < i))) {
                idx++;
            }

            if (idx == qFlightPlan.AnzEntries()) {
                std::cout << ".";
                continue;
            }

            auto id = qFlightPlan[idx].ObjectId;
            if (id < 0) {
                continue;
            }

            if (qFlightPlan[idx].Startdate < day || (qFlightPlan[idx].Startdate == day && qFlightPlan[idx].Startzeit <= i)) {
                setColorForFlightJob(qFlightPlan[idx].ObjectType);
                std::cout << static_cast<char>('A' + (idx % 26));
                resetColor();
            } else {
                std::cout << ".";
            }
        }
        std::cout << std::endl;
    }
}

ScheduleInfo calculateScheduleInfo(const PLAYER &qPlayer, SLONG planeId) {
    if (qPlayer.Planes.IsInAlbum(planeId) == 0) {
        return {};
    }

    ScheduleInfo info;
    info.numPlanes = 1;

    bool first = true;
    auto &qPlane = qPlayer.Planes[planeId];
    auto &qFlightPlan = qPlane.Flugplan.Flug;
    std::unordered_map<SLONG, bool> jobs; /* to only count freight jobs once */
    for (SLONG c = 0; c < qFlightPlan.AnzEntries(); c++) {
        const auto &qFPE = qFlightPlan[c];
        if (qFPE.ObjectType <= 0) {
            continue;
        }

        if (first) {
            first = false;
            info.scheduleStart = {qFPE.Startdate, qFPE.Startzeit};
        }
        info.scheduleEnd = {qFPE.Landedate, qFPE.Landezeit + 1};

        if (qFPE.ObjectType != 3) {
            info.hoursFlights += 24 * (qFPE.Landedate - qFPE.Startdate) + (qFPE.Landezeit + 1 - qFPE.Startzeit);
        } else {
            info.hoursAutoFlights += 24 * (qFPE.Landedate - qFPE.Startdate) + (qFPE.Landezeit + 1 - qFPE.Startzeit);
        }

        info.miles += Cities.CalcDistance(qFPE.VonCity, qFPE.NachCity) / 1609;

        if (qFPE.ObjectType == 4) {
            /* give premium only once */
            if (jobs.find(qFPE.ObjectId) == jobs.end()) {
                jobs[qFPE.ObjectId] = true;

                info.gain += qFlightPlan[c].GetEinnahmen(qPlayer.PlayerNum, qPlane);
                info.freightJobs += 1;

                const auto &job = qPlayer.Frachten[qFPE.ObjectId];
                assert(job.jobType >= 0 && job.jobType < info.jobTypes.size());
                assert(job.jobSizeType >= 0 && job.jobSizeType < info.jobSizeTypes.size());
                info.jobTypes[job.jobType]++;
                info.jobSizeTypes[job.jobSizeType]++;
            }
        } else if (qFPE.ObjectType == 2) {
            info.gain += qFlightPlan[c].GetEinnahmen(qPlayer.PlayerNum, qPlane);
            info.jobs += 1;

            const auto &job = qPlayer.Auftraege[qFPE.ObjectId];
            assert(job.jobType >= 0 && job.jobType < info.jobTypes.size());
            assert(job.jobSizeType >= 0 && job.jobSizeType < info.jobSizeTypes.size());
            info.jobTypes[job.jobType]++;
            info.jobSizeTypes[job.jobSizeType]++;

            if (job.bUhrigFlight != 0) {
                info.uhrigFlights += 1;
            }
        } else {
            info.gain += qFlightPlan[c].GetEinnahmen(qPlayer.PlayerNum, qPlane);
        }
        info.gain -= CalculateFlightCostNoTank(qFPE.VonCity, qFPE.NachCity, qPlane.ptVerbrauch, qPlane.ptGeschwindigkeit);

        if (qFPE.ObjectType == 1 || qFPE.ObjectType == 2) {
            info.passengers += qFPE.Passagiere + qFPE.PassagiereFC;
        } else if (qFPE.ObjectType == 4) {
            info.tons += qPlane.ptPassagiere / 10;
        }
    }
    return info;
}

SLONG checkFlightJobs(const PLAYER &qPlayer, bool printOnErrorOnly) {
    SLONG nIncorrect = 0;
    SLONG nPlanes = 0;
    std::unordered_map<SLONG, CString> assignedJobs;
    std::unordered_map<SLONG, FreightInfo> freightTons;
    Helper::ScheduleInfo overallInfo;
    for (SLONG c = 0; c < qPlayer.Planes.AnzEntries(); c++) {
        if (qPlayer.Planes.IsInAlbum(c) == 0) {
            continue;
        }
        nIncorrect += _checkPlaneSchedule(qPlayer, qPlayer.Planes[c], assignedJobs, freightTons, printOnErrorOnly);
        overallInfo += calculateScheduleInfo(qPlayer, c);
        nPlanes++;
    }

    /* check whether all freight jobs are fully scheduled */
    for (const auto &iter : freightTons) {
        const auto &qAuftrag = qPlayer.Frachten[iter.first];
        const auto &info = iter.second;
        std::stringstream ss;
        for (SLONG i = 0; i < info.planeNames.size(); i++)
        {
            ss << info.tonsPerPlane[i] << "t on " << info.planeNames[i].c_str();
            if (i < info.planeNames.size() - 1) {

                ss << ", ";
            }
        }
        if (info.tonsOpen > 0) {
            hprintf("Helper::checkPlaneSchedule(): Note: There are still %d tons open for job %s (%s)", info.tonsOpen, getFreightName(qAuftrag).c_str(), ss.str().c_str());
        }
        if ((-info.tonsOpen) >= info.smallestDecrement) {
            hprintf("Helper::checkPlaneSchedule(): Note: At least one instance of job %s (%s) can be removed (overscheduled: %ld, smallest: %ld)",
                        getFreightName(qAuftrag).c_str(), ss.str().c_str(), (-info.tonsOpen), info.smallestDecrement);
        }
    }

    hprintf("Helper::checkFlightJobs(): %s: Found %ld problems for %ld planes.", (LPCTSTR)qPlayer.AirlineX, nIncorrect, nPlanes);
    overallInfo.printGain();
    return nIncorrect;
}

void printAllSchedules(bool infoOnly) {
    for (SLONG d = 0; d < 4; d++) {
        const auto &qPlayer = Sim.Players.Players[d];
        hprintf("========== %s ==========", (LPCTSTR)qPlayer.AirlineX);
        checkFlightJobs(qPlayer, infoOnly);
        hprintf("==============================");
    }
}

bool checkRoomOpen(SLONG roomId) {
    SLONG time = Sim.Time;
    switch (roomId) {
    case ACTION_VISITDUTYFREE:
        return (time >= timeDutyOpen && ((Sim.Weekday != 5 && Sim.Weekday != 6) || time <= timeDutyClose - 60000));
    case ACTION_BUY_KEROSIN:
        [[fallthrough]];
    case ACTION_BUY_KEROSIN_TANKS:
        [[fallthrough]];
    case ACTION_VISITARAB:
        return (Sim.Difficulty >= DIFF_EASY || Sim.Difficulty == DIFF_FREEGAME) && (time >= timeArabOpen && Sim.Weekday != 6);
    case ACTION_CHECKAGENT1:
        return (time <= timeLastClose - 60000 && Sim.Weekday != 5 && GlobalUse(USE_TRAVELHOLDING));
    case ACTION_BUYUSEDPLANE:
        return (time >= timeMuseOpen && Sim.Weekday != 5 && Sim.Weekday != 6);
    case ACTION_CHECKAGENT2:
        return (time <= timeReisClose - 60000 && GlobalUse(USE_TRAVELHOLDING));
    case ACTION_BUYNEWPLANE:
        return (time <= timeMaklClose - 60000);
    case ACTION_WERBUNG:
        [[fallthrough]];
    case ACTION_WERBUNG_ROUTES:
        [[fallthrough]];
    case ACTION_VISITADS:
        return (Sim.Difficulty >= DIFF_NORMAL || Sim.Difficulty == DIFF_FREEGAME) && (time >= timeWerbOpen && Sim.Weekday != 5 && Sim.Weekday != 6);
    case ACTION_VISITSECURITY:
        [[fallthrough]];
    case ACTION_VISITSECURITY2:
        return (Sim.nSecOutDays <= 0);
    case ACTION_VISITROUTEBOX:
        [[fallthrough]];
    case ACTION_VISITROUTEBOX2:
        return (Sim.Difficulty >= DIFF_EASY || Sim.Difficulty == DIFF_FREEGAME);
    case ACTION_CHECKAGENT3:
        return (Sim.Difficulty >= DIFF_ADDON01 || Sim.Difficulty == DIFF_FREEGAME);
    case ACTION_VISITNASA:
        return (Sim.Difficulty == DIFF_FINAL || Sim.Difficulty == DIFF_ADDON10);
    default:
        return true;
    }
    return true;
}

const char *getItemName(SLONG item) {
    switch (item) {
    case ITEM_LAPTOP:
        return "Laptop";
    case ITEM_HANDY:
        return "Handy";
    case ITEM_NOTEBOOK:
        return "Filofax";
    case ITEM_MG:
        return "MG";
    case ITEM_BIER:
        return "Beer";
    case ITEM_ZIGARRE:
        return "Cigarette";
    case ITEM_OEL:
        return "Oilcan";
    case ITEM_POSTKARTE:
        return "Postcard";
    case ITEM_TABLETTEN:
        return "Pills";
    case ITEM_SPINNE:
        return "Tarantula";
    case ITEM_DART:
        return "Dart";
    case ITEM_DISKETTE:
        return "Floppy disk";
    case ITEM_BH:
        return "BH";
    case ITEM_HUFEISEN:
        return "Horseshoe";
    case ITEM_PRALINEN:
        return "Pralines";
    case ITEM_PRALINEN_A:
        return "Pralines (spiked)";
    case ITEM_PAPERCLIP:
        return "Paperclip";
    case ITEM_GLUE:
        return "Glue";
    case ITEM_GLOVE:
        return "Gloves";
    case ITEM_REDBULL:
        return "Redbull";
    case ITEM_STINKBOMBE:
        return "Stinkbomb";
    case ITEM_GLKOHLE:
        return "Ember";
    case ITEM_KOHLE:
        return "Ember (cold)";
    case ITEM_ZANGE:
        return "Pliers";
    case ITEM_PARFUEM:
        return "Perfume";
    case ITEM_XPARFUEM:
        return "Stinking perfume";
    default:
        redprintf("BotHelper.cpp: Default case should not be reached.");
        DebugBreak();
        return "INVALID";
    }
    return "INVALID";
}

} // namespace Helper
#ifndef BOT_HELPER_H_
#define BOT_HELPER_H_

#include <array>
#include <climits>
#include <iostream>
#include <optional>

#include "compat.h"
#include "compat_misc.h"

class PlaneTime {
  public:
    PlaneTime() = default;
    PlaneTime(int date, int time) : mDate(date), mTime(time) { normalize(); }

    int getDate() const { return mDate; }
    int getHour() const { return mTime; }
    int convertToHours() const { return 24 * mDate + mTime; }

    PlaneTime &operator+=(int delta) {
        mTime += delta;
        normalize();
        return *this;
    }

    PlaneTime &operator-=(int delta) {
        mTime -= delta;
        normalize();
        return *this;
    }
    PlaneTime operator+(int delta) const {
        PlaneTime t = *this;
        t += delta;
        return t;
    }
    PlaneTime operator-(int delta) const {
        PlaneTime t = *this;
        t -= delta;
        return t;
    }
    int operator-(const PlaneTime &time) const {
        PlaneTime t = *this - time.convertToHours();
        return t.convertToHours();
    }
    bool operator==(const PlaneTime &other) const { return (mDate == other.mDate && mTime == other.mTime); }
    bool operator!=(const PlaneTime &other) const { return (mDate != other.mDate || mTime != other.mTime); }
    bool operator>(const PlaneTime &other) const {
        if (mDate == other.mDate) {
            return (mTime > other.mTime);
        }
        return (mDate > other.mDate);
    }
    bool operator>=(const PlaneTime &other) const {
        if (mDate == other.mDate) {
            return (mTime >= other.mTime);
        }
        return (mDate > other.mDate);
    }
    bool operator<(const PlaneTime &other) const { return other > *this; }
    bool operator<=(const PlaneTime &other) const { return other >= *this; }
    void setDate(int date) {
        mDate = date;
        mTime = 0;
    }

  private:
    void normalize() {
        while (mTime >= 24) {
            mTime -= 24;
            mDate++;
        }
        while (mTime < 0) {
            mTime += 24;
            mDate--;
        }
    }
    int mDate{0};
    int mTime{0};
};

namespace Helper {

CString getWeekday(UWORD date);
CString getWeekday(const PlaneTime &time);

struct FreightInfo {
    std::vector<CString> planeNames;
    std::vector<SLONG> tonsPerPlane;
    SLONG tonsOpen{0};
    SLONG smallestDecrement{INT_MAX};
};

struct ScheduleInfo {
    SLONG jobs{0};
    SLONG freightJobs{0};
    SLONG gain{0};
    SLONG passengers{0};
    SLONG tons{0};
    SLONG miles{0};
    SLONG uhrigFlights{0};
    SLONG hoursFlights{0};
    SLONG hoursAutoFlights{0};
    SLONG numPlanes{0};
    PlaneTime scheduleStart{INT_MAX, 0};
    PlaneTime scheduleEnd{0, 0};
    /* for job statistics */
    std::array<SLONG, 5> jobTypes{};
    std::array<SLONG, 6> jobSizeTypes{};

    DOUBLE getRatioFlights() { return 100.0 * hoursFlights / ((scheduleEnd - scheduleStart) * numPlanes); }
    DOUBLE getRatioAutoFlights() { return 100.0 * hoursAutoFlights / ((scheduleEnd - scheduleStart) * numPlanes); }

    ScheduleInfo &operator+=(ScheduleInfo delta) {
        jobs += delta.jobs;
        freightJobs += delta.freightJobs;
        gain += delta.gain;
        passengers += delta.passengers;
        tons += delta.tons;
        miles += delta.miles;
        uhrigFlights += delta.uhrigFlights;
        hoursFlights += delta.hoursFlights;
        hoursAutoFlights += delta.hoursAutoFlights;
        numPlanes += delta.numPlanes;
        scheduleStart = std::min(scheduleStart, delta.scheduleStart);
        scheduleEnd = std::max(scheduleEnd, delta.scheduleEnd);
        /* for job statistics */
        for (SLONG i = 0; i < jobTypes.size(); i++) {
            jobTypes[i] += delta.jobTypes[i];
        }
        for (SLONG i = 0; i < jobSizeTypes.size(); i++) {
            jobSizeTypes[i] += delta.jobSizeTypes[i];
        }
        return *this;
    }

    void printGain() {
        hprintf("Schedule (%s %d - %s %d) with %ld planes gains %s $.", (LPCTSTR)getWeekday(scheduleStart), scheduleStart.getHour(),
                (LPCTSTR)getWeekday(scheduleEnd), scheduleEnd.getHour(), numPlanes, Insert1000erDots(gain).c_str());
    }
    void printDetails() {
        hprintf("====================");
        printGain();

        if (uhrigFlights > 0) {
            hprintf("Flying %ld jobs (%ld from Uhrig, %ld passengers), %ld freight jobs (%ld tons) and %ld miles.", jobs, uhrigFlights, passengers, freightJobs,
                    tons, miles);
        } else {
            hprintf("Flying %ld jobs (%ld passengers), %ld freight jobs (%ld tons) and %ld miles.", jobs, passengers, freightJobs, tons, miles);
        }
        hprintf("%.1f %% of plane schedule are regular flights, %.1f %% are automatic flights.", getRatioFlights(), getRatioAutoFlights());

        std::array<CString, 5> typeStr{"normal", "later", "highriskreward", "scam", "no fine"};
        std::array<CString, 6> sizeStr{"VIP", "S", "M", "L", "XL", "XXL"};
        printf("Job types: ");
        for (SLONG i = 0; i < jobTypes.size(); i++) {
            printf("%.0f %% %s", 100.0 * jobTypes[i] / (jobs + freightJobs), (LPCTSTR)typeStr[i]);
            if (i < jobTypes.size() - 1) {
                printf(", ");
            }
        }
        printf("\nJob sizes: ");
        for (SLONG i = 0; i < jobSizeTypes.size(); i++) {
            printf("%.0f %% %s", 100.0 * jobSizeTypes[i] / (jobs + freightJobs), (LPCTSTR)sizeStr[i]);
            if (i < jobSizeTypes.size() - 1) {
                printf(", ");
            }
        }
        printf("\n");
        hprintf("====================");
    }
};

void printJob(const CAuftrag &qAuftrag);
void printRoute(const CRoute &qRoute);
void printFreight(const CFracht &qAuftrag);

std::string getRouteName(const CRoute &qRoute);
std::string getJobName(const CAuftrag &qAuftrag);
std::string getFreightName(const CFracht &qAuftrag);

void printFPE(const CFlugplanEintrag &qFPE);

const CFlugplanEintrag *getLastFlight(const CPlane &qPlane);
const CFlugplanEintrag *getLastFlightNotAfter(const CPlane &qPlane, PlaneTime ignoreFrom);
std::pair<PlaneTime, int> getPlaneAvailableTimeLoc(const CPlane &qPlane, std::optional<PlaneTime> ignoreFrom, std::optional<PlaneTime> earliest);

SLONG checkPlaneSchedule(const PLAYER &qPlayer, SLONG planeId, bool printOnErrorOnly);
SLONG checkPlaneSchedule(const PLAYER &qPlayer, const CPlane &qPlane, bool printOnErrorOnly);
SLONG _checkPlaneSchedule(const PLAYER &qPlayer, const CPlane &qPlane, std::unordered_map<SLONG, CString> &assignedJobs,
                          std::unordered_map<SLONG, FreightInfo> &freightTons, bool printOnErrorOnly);
SLONG checkFlightJobs(const PLAYER &qPlayer, bool printOnErrorOnly);
void printFlightJobs(const PLAYER &qPlayer, SLONG planeId);
void printFlightJobs(const PLAYER &qPlayer, const CPlane &qPlane);

ScheduleInfo calculateScheduleInfo(const PLAYER &qPlayer, SLONG planeId);

void printAllSchedules(bool infoOnly);

bool checkRoomOpen(SLONG roomId);

const char *getItemName(SLONG item);

} // namespace Helper

#endif // BOT_HELPER_H_
#include "BotPlaner.h"

#include "BotHelper.h"
#include "compat_global.h"
#include "compat_misc.h"
#include "GameMechanic.h"

#include <array>
#include <chrono>
#include <iostream>

// #define PRINT_DETAIL 1
// #define PRINT_OVERALL 1

int kNumToAdd = 0;
int kNumBestToAdd = 2;
int kNumToRemove = 1;
int kTempStart = 1000;
int kTempStep = 100;
extern const int kScheduleForNextDays;

inline int pathLength(const Graph &g, int start) {
    int n = g.nodeState[start].nextNode;
    int num = 0;
    while (n != -1) {
        num++;
        n = g.nodeState[n].nextNode;
    }
    return num;
}

inline bool SA_accept(int diff, double temperature, int rand) {
    if (diff > 0) {
        return true;
    }
    auto probability = static_cast<int>(std::round(100 * exp(diff / temperature)));
    return rand <= probability;
}

void BotPlaner::printForPlane(const char *txt, int planeIdx, bool printOnErrorOnly) {
    (void)txt;
    (void)planeIdx;
    (void)printOnErrorOnly;
#ifdef PRINT_DETAIL
    hprintf("=== %s ===", txt);
    auto &planeState = mPlaneStates[planeIdx];
    genSolutionsFromGraph(planeIdx);
    takeJobs(planeState.currentSolution);
    GameMechanic::killFlightPlanFrom(qPlayer, planeState.planeId, mScheduleFromTime.getDate(), mScheduleFromTime.getHour());
    bool ok = applySolutionForPlane(qPlayer, planeState.planeId, planeState.currentSolution);
    Helper::checkPlaneSchedule(qPlayer, qPlanes[planeState.planeId], printOnErrorOnly && ok);
#endif
}

void BotPlaner::savePath(int planeIdx, std::vector<int> &path) const {
    auto &planeState = mPlaneStates[planeIdx];
    auto &g = mGraphs[planeState.planeTypeId];
    int n = g.nodeState[planeIdx].nextNode;
    path.clear();
    while (n != -1) {
        path.push_back(n);
        n = g.nodeState[n].nextNode;
    }
}

void BotPlaner::restorePath(int planeIdx, const std::vector<int> &path) {
    auto &planeState = mPlaneStates[planeIdx];
    auto &g = mGraphs[planeState.planeTypeId];
    int whereToInsert = planeIdx;
    for (int n : path) {
        insertNode(g, planeIdx, whereToInsert, n);
        whereToInsert = n;
    }
}

void BotPlaner::killPath(int planeIdx) {
    auto &planeState = mPlaneStates[planeIdx];
    auto &g = mGraphs[planeState.planeTypeId];

    int n = g.nodeState[planeIdx].nextNode;
    g.nodeState[planeIdx].nextNode = -1;
    while (n != -1) {
        const auto &curInfo = g.nodeInfo[n];
        int nextNode = g.nodeState[n].nextNode;

        mJobList[curInfo.jobIdx].unschedule(g.planeTypePassengers);

        g.nodeState[n].cameFrom = -1;
        g.nodeState[n].nextNode = -1;

        n = nextNode;
    }

    planeState.currentPremium = 0;
    planeState.currentCost = 0;
    planeState.numNodes = 0;
}

void BotPlaner::printNodeInfo(const Graph &g, int nodeIdx) const {
    (void)g;
    (void)nodeIdx;
#ifdef PRINT_DETAIL
    const auto &curInfo = g.nodeInfo[nodeIdx];
    const auto &curState = g.nodeState[nodeIdx];
    if (nodeIdx < g.nPlanes) {
        auto &qPlaneState = mPlaneStates[nodeIdx];
        const auto &qPlane = qPlanes[qPlaneState.planeId];
        hprintf("Node %d is start for plane %s, available %s %d", nodeIdx, (LPCTSTR)qPlane.Name, (LPCTSTR)Helper::getWeekday(qPlaneState.availTime.getDate()),
                qPlaneState.availTime.getHour());
    } else {
        const auto &qJob = mJobList[curInfo.jobIdx];
        if (qJob.isScheduled()) {
            hprintf("Node %d is job %s (scheduled, starting %s %d)", nodeIdx, qJob.getName().c_str(), (LPCTSTR)Helper::getWeekday(curState.startTime.getDate()),
                    curState.startTime.getHour());
        } else {
            hprintf("Node %d is job %s (unscheduled)", nodeIdx, qJob.getName().c_str());
        }
    }
#endif
}

bool BotPlaner::shiftLeft(Graph &g, int nodeToShift, int shiftT, bool commit) {
    if (shiftT <= 0) {
        return false;
    }
    int currentNode = nodeToShift;
    auto currentTime = g.nodeState[currentNode].startTime - shiftT;

    while (true) {
        auto &curState = g.nodeState[currentNode];
        const auto &curInfo = g.nodeInfo[currentNode];

        /* check if we can shift this node */
        if (currentNode < g.nPlanes) {
            assert(!commit);
            return false;
        }
        if (currentTime.getDate() < curInfo.earliest) {
            assert(!commit);
            return false;
        }

        /* shift node */
        if (commit) {
            curState.startTime = currentTime;
        }

        int prevNode = curState.cameFrom;
        if (prevNode == -1) {
            break;
        }

        /* calculate new start time of previous node */
        currentTime -= g.adjMatrix[prevNode][currentNode].duration;
        currentTime -= g.nodeInfo[prevNode].duration;

        /* check if we have to move previous node as well */
        if (currentTime >= g.nodeState[prevNode].startTime) {
            break;
        }

        currentNode = prevNode;
    }
    return true;
}

bool BotPlaner::shiftRight(Graph &g, int nodeToShift, int shiftT, bool commit) {
    if (shiftT <= 0) {
        return false;
    }
    int currentNode = nodeToShift;
    auto currentTime = g.nodeState[currentNode].startTime + shiftT;

    while (true) {
        auto &curState = g.nodeState[currentNode];
        const auto &curInfo = g.nodeInfo[currentNode];

        /* check if we can shift this node */
        if (currentTime.getDate() > Sim.Date + kScheduleForNextDays) {
            assert(!commit);
            return false;
        }
        if (currentTime.getDate() > curInfo.latest) {
            assert(!commit);
            return false;
        }

        /* shift node */
        if (commit) {
            curState.startTime = currentTime;
        }

        int nextNode = curState.nextNode;
        if (nextNode == -1) {
            break;
        }
        auto &nextState = g.nodeState[nextNode];

        /* calculate new start time of next node */
        currentTime += curInfo.duration;
        currentTime += g.adjMatrix[currentNode][nextNode].duration;
        assert(g.adjMatrix[currentNode][nextNode].duration >= 0);

        /* check if we have to move next node as well */
        if (currentTime <= nextState.startTime) {
            break;
        }

        currentNode = nextNode;
    }
    return true;
}

int BotPlaner::makeRoom(Graph &g, int nodeToMoveLeft, int nodeToMoveRight) {
    assert(nodeToMoveLeft >= 0);
    assert(nodeToMoveRight >= g.nPlanes || nodeToMoveRight == -1);

#ifdef PRINT_DETAIL
    if (nodeToMoveRight != -1) {
        auto currentTime = g.nodeState[nodeToMoveLeft].startTime;
        currentTime += g.nodeInfo[nodeToMoveLeft].duration;
        currentTime += g.adjMatrix[nodeToMoveLeft][nodeToMoveRight].duration;
        auto gapTime = g.nodeState[nodeToMoveRight].startTime - currentTime;
        assert(gapTime >= 0);
    }
#endif

    int sLeft = 1;
    int sRight = 1;
    if (nodeToMoveLeft >= g.nPlanes) {
        while (sLeft < 24 && shiftLeft(g, nodeToMoveLeft, sLeft, false)) {
            sLeft++;
        }
    }
    if (nodeToMoveRight >= g.nPlanes) {
        while (sRight < 24 && shiftRight(g, nodeToMoveRight, sRight, false)) {
            sRight++;
        }
    }

#ifdef PRINT_DETAIL
    if (nodeToMoveLeft >= g.nPlanes && nodeToMoveRight >= g.nPlanes) {
        const auto &prevJob = mJobList[g.nodeInfo[nodeToMoveLeft].jobIdx];
        const auto &job = mJobList[g.nodeInfo[nodeToMoveRight].jobIdx];
        std::cout << "Make room between " << prevJob.getName().c_str() << " and " << job.getName().c_str() << std::endl;
    } else if (nodeToMoveLeft >= g.nPlanes) {
        const auto &prevJob = mJobList[g.nodeInfo[nodeToMoveLeft].jobIdx];
        std::cout << "Make room after " << prevJob.getName().c_str() << std::endl;
    } else if (nodeToMoveRight >= g.nPlanes) {
        const auto &job = mJobList[g.nodeInfo[nodeToMoveRight].jobIdx];
        std::cout << "Make room before " << job.getName().c_str() << std::endl;
    }
    std::cout << "Maximum shift: " << sLeft - 1 << ", " << sRight - 1 << std::endl;
#endif

    shiftLeft(g, nodeToMoveLeft, sLeft - 1, true);
    shiftRight(g, nodeToMoveRight, sRight - 1, true);

    if (nodeToMoveRight == -1) {
        return 99;
    }

    auto currentTime = g.nodeState[nodeToMoveLeft].startTime;
    currentTime += g.nodeInfo[nodeToMoveLeft].duration;
    currentTime += g.adjMatrix[nodeToMoveLeft][nodeToMoveRight].duration;
    auto gapTime = g.nodeState[nodeToMoveRight].startTime - currentTime;
    assert(gapTime >= 0);
    return gapTime;
}

void BotPlaner::applySolutionToGraph() {
    for (int p = 0; p < mPlaneStates.size(); p++) {
        auto &qPlaneState = mPlaneStates[p];
        auto &g = mGraphs[qPlaneState.planeTypeId];

        int currentNode = p;
        int autoFlightDuration = -1;
        const auto &qFlightPlan = qPlanes[qPlaneState.planeId].Flugplan.Flug;
        for (int d = 0; d < qFlightPlan.AnzEntries(); d++) {
            const auto &qFPE = qFlightPlan[d];
            if (qFPE.ObjectType <= 0) {
                break;
            }

            auto planeTime = PlaneTime{qFPE.Startdate, qFPE.Startzeit};
            if (planeTime < qPlaneState.availTime) {
                continue;
            }

            if (qFPE.Okay != 0) {
                redprintf("BotPlaner::applySolutionToGraph(): Not scheduled correctly, skipping: %ld", qFPE.ObjectId);
                continue;
            }

            if (qFPE.ObjectType == 2 || qFPE.ObjectType == 4) {
                int nextNode = -1;
                if (qFPE.ObjectType == 2) {
                    auto it = mExistingJobsById.find(qFPE.ObjectId);
                    if (it == mExistingJobsById.end()) {
                        redprintf("BotPlaner::applySolutionToGraph(): Unknown job in flight plan: %ld", qFPE.ObjectId);
                        continue;
                    }
                    int jobIdx = it->second;
                    nextNode = g.getNode(jobIdx);
                } else {
                    auto it = mExistingFreightJobsById.find(qFPE.ObjectId);
                    if (it == mExistingFreightJobsById.end()) {
                        redprintf("BotPlaner::applySolutionToGraph(): Unknown freight job in flight plan: %ld", qFPE.ObjectId);
                        continue;
                    }
                    int jobIdx = it->second;
                    nextNode = g.getNode(jobIdx);
                    while (g.nodeState[nextNode].cameFrom != -1 && g.nodeInfo[nextNode].jobIdx == jobIdx) {
                        nextNode++;
                    }
                    if (g.nodeInfo[nextNode].jobIdx != jobIdx) {
                        redprintf("BotPlaner::applySolutionToGraph(): Not enough node instances for freight job: %ld", qFPE.ObjectId);
                        return;
                    }
                }

                /* check duration of any previous automatic flight */
                if (autoFlightDuration != -1 && autoFlightDuration != g.adjMatrix[currentNode][nextNode].duration) {
                    redprintf("BotPlaner::applySolutionToGraph(): Duration of automatic flight does not match before FPE: %ld", qFPE.ObjectId);
                }

                insertNode(g, p, currentNode, nextNode);
                currentNode = nextNode;

                autoFlightDuration = -1;
            } else if (qFPE.ObjectType == 3) {
                assert(autoFlightDuration == -1);
                autoFlightDuration = 24 * (qFPE.Landedate - qFPE.Startdate) + (qFPE.Landezeit - qFPE.Startzeit);
                autoFlightDuration += kDurationExtra;
            }
        }
    }
}

void BotPlaner::genSolutionsFromGraph(int planeIdx) {
    auto &planeState = mPlaneStates[planeIdx];
    const auto &g = mGraphs[planeState.planeTypeId];

    planeState.currentSolution = {planeState.currentPremium - planeState.currentCost};
    planeState.currentSolution.planeId = planeState.planeId;
    planeState.currentSolution.scheduleFromTime = mScheduleFromTime;

    auto &qJobList = planeState.currentSolution.jobs;
    int node = g.nodeState[planeIdx].nextNode;
    while (node != -1) {
        int jobIdx = g.nodeInfo[node].jobIdx;
        assert(mJobList[jobIdx].isScheduled());

        qJobList.emplace_back(jobIdx, g.nodeState[node].startTime, g.nodeState[node].startTime + g.nodeInfo[node].duration);
        qJobList.back().bIsFreight = mJobList[jobIdx].isFreight();

        node = g.nodeState[node].nextNode;
    }
}

bool BotPlaner::canInsert(const Graph &g, int currentNode, int nextNode) const {
    assert(nextNode >= g.nPlanes && nextNode < g.nNodes);
    const auto &nextInfo = g.nodeInfo[nextNode];

#ifdef PRINT_DETAIL
    std::cout << std::endl;
    std::cout << "??? Now examining node: ";
    printNodeInfo(g, nextNode);
#endif

    if (g.adjMatrix[currentNode][nextNode].duration < 0) {
        return false; /* no edge */
    }

    int jobIdx = nextInfo.jobIdx;
    if (mJobList[jobIdx].isFullyScheduled()) {
        return false; /* job already assigned */
    }

    auto tEarliest = g.nodeState[currentNode].startTime;
    tEarliest += g.nodeInfo[currentNode].duration;
    tEarliest += g.adjMatrix[currentNode][nextNode].duration;
    if (tEarliest.getDate() > nextInfo.latest) {
        return false; /* we are too late */
    }

    if (tEarliest.getDate() < nextInfo.earliest) {
        tEarliest.setDate(nextInfo.earliest);
    }

    if (tEarliest.getDate() > Sim.Date + kScheduleForNextDays) {
        return false; /* we are too late */
    }

    /* if the current node already has a successor, then we need to check
     * whether the new node can be inserted inbetween.
     * We must not shift it by even one 1 hour since the makeRoom function
     * already pushed everything as far back as possible. */
    int overnextNode = g.nodeState[currentNode].nextNode;
    if (overnextNode != -1) {
        auto tEarliestOvernext = tEarliest + nextInfo.duration;
        int duration = g.adjMatrix[nextNode][overnextNode].duration;
        tEarliestOvernext += duration;
        if (duration < 0 || tEarliestOvernext > g.nodeState[overnextNode].startTime) {
            return false; /* no room */
        }
    }
    return true;
}

int BotPlaner::findBestNeighbor(const Graph &g, int currentNode, int choice) const {
    const auto &curInfo = g.nodeInfo[currentNode];

    /* determine next node for plane */
    int iter = 0;
    int outIdx = -1;
    for (; iter < curInfo.bestNeighbors.size(); iter++) {
        outIdx = (iter + choice) % curInfo.bestNeighbors.size();
        if (canInsert(g, currentNode, curInfo.bestNeighbors[outIdx])) {
            break;
        }
    }
    if (iter == curInfo.bestNeighbors.size()) {
        return -1;
    }

#ifdef PRINT_DETAIL
    std::cout << "??? Select node: " << curInfo.bestNeighbors[outIdx] << std::endl << std::endl;
    printNodeInfo(g, curInfo.bestNeighbors[outIdx]);
#endif
    return curInfo.bestNeighbors[outIdx];
}

void BotPlaner::insertNode(Graph &g, int planeIdx, int currentNode, int nextNode) {
    assert(nextNode >= g.nPlanes && nextNode < g.nNodes);

    printForPlane("insertNode() enter", planeIdx, false);

    auto &qPlaneState = mPlaneStates[planeIdx];
    const auto &nextInfo = g.nodeInfo[nextNode];

    /* edge */
    qPlaneState.currentCost += g.adjMatrix[currentNode][nextNode].cost;
    auto currentTime = g.nodeState[currentNode].startTime;
    currentTime += g.nodeInfo[currentNode].duration;
    currentTime += g.adjMatrix[currentNode][nextNode].duration;
    assert(g.adjMatrix[currentNode][nextNode].duration >= 0);

    /* job premium */
    qPlaneState.currentPremium += nextInfo.premium;

    /* job duration */
    if (currentTime.getDate() < nextInfo.earliest) {
        currentTime.setDate(nextInfo.earliest);
    }
    g.nodeState[nextNode].startTime = currentTime;
    currentTime += nextInfo.duration;

    /* assign job */
    //assert(!mJobList[nextInfo.jobIdx].isFullyScheduled());
    mJobList[nextInfo.jobIdx].schedule(g.planeTypePassengers);

    /* did current already have a successor? This will now become the overnext node */
    int overnextNode = g.nodeState[currentNode].nextNode;
    if (overnextNode != -1) {
        g.nodeState[nextNode].nextNode = overnextNode;
        g.nodeState[overnextNode].cameFrom = nextNode;

        /* re-calc edge cost */
        qPlaneState.currentCost -= g.adjMatrix[currentNode][overnextNode].cost;
        assert(g.adjMatrix[currentNode][overnextNode].duration >= 0);
        qPlaneState.currentCost += g.adjMatrix[nextNode][overnextNode].cost;
        assert(g.adjMatrix[nextNode][overnextNode].duration >= 0);
    }

#ifdef PRINT_DETAIL
    if (overnextNode != -1) {
        std::cout << ">>> Node " << nextNode << " is inserted after " << currentNode << " and before " << overnextNode << std::endl;
    } else {
        std::cout << ">>> Node " << nextNode << " is inserted after " << currentNode << " and is the last node" << std::endl;
    }
    printNodeInfo(g, currentNode);
    printNodeInfo(g, nextNode);
    if (overnextNode != -1) {
        printNodeInfo(g, overnextNode);
    }
#endif

    g.nodeState[currentNode].nextNode = nextNode;
    g.nodeState[nextNode].cameFrom = currentNode;

    qPlaneState.numNodes++;
    assert(pathLength(g, planeIdx) == qPlaneState.numNodes);

    printForPlane("insertNode() leaving", planeIdx, true);
}

void BotPlaner::removeNode(Graph &g, int planeIdx, int currentNode) {
    assert(currentNode >= g.nPlanes && currentNode < g.nNodes);

    printForPlane("removeNode() enter", planeIdx, true);

    auto &qPlaneState = mPlaneStates[planeIdx];
    const auto &curInfo = g.nodeInfo[currentNode];

    /* go one node back */
    int prevNode = g.nodeState[currentNode].cameFrom;
    assert(prevNode >= 0);

    /* job premium */
    qPlaneState.currentPremium -= curInfo.premium;

    /* edge cost */
    qPlaneState.currentCost -= g.adjMatrix[prevNode][currentNode].cost;
    assert(g.adjMatrix[prevNode][currentNode].duration >= 0);

    /* unassign job */
    assert(mJobList[curInfo.jobIdx].isScheduled());
    mJobList[curInfo.jobIdx].unschedule(g.planeTypePassengers);

    qPlaneState.numNodes--;
    assert(qPlaneState.numNodes >= 0);

    /* link next node to previous node */
    int nextNode = g.nodeState[currentNode].nextNode;
    if (nextNode != -1) {
        g.nodeState[prevNode].nextNode = nextNode;
        g.nodeState[nextNode].cameFrom = prevNode;

        /* re-calc edge cost */
        qPlaneState.currentCost -= g.adjMatrix[currentNode][nextNode].cost;
        assert(g.adjMatrix[currentNode][nextNode].duration >= 0);
        qPlaneState.currentCost += g.adjMatrix[prevNode][nextNode].cost;
        assert(g.adjMatrix[prevNode][nextNode].duration >= 0);
    } else {
        g.nodeState[prevNode].nextNode = -1;
    }

    /* unlink current node */
    g.nodeState[currentNode].cameFrom = -1;
    g.nodeState[currentNode].nextNode = -1;
    g.nodeState[currentNode].startTime = {};

    assert(pathLength(g, planeIdx) == qPlaneState.numNodes);

#ifdef PRINT_DETAIL
    if (nextNode != -1) {
        std::cout << "<<< Node " << currentNode << " is removed. Was after " << prevNode << " and before " << nextNode << std::endl;
    } else {
        std::cout << "<<< Node " << currentNode << " is removed. Was after " << prevNode << " and is the last node" << std::endl;
    }
    printNodeInfo(g, prevNode);
    printNodeInfo(g, currentNode);
    if (nextNode != -1) {
        printNodeInfo(g, nextNode);
    }
#endif

    printForPlane("removeNode() leaving", planeIdx, true);
}

int BotPlaner::runRemoveWorst(int planeIdx, int numToRemove) {
    auto &planeState = mPlaneStates[planeIdx];
    auto &g = mGraphs[planeState.planeTypeId];

    printForPlane("runRemoveWorst() enter", planeIdx, true);

    /* remove some nodes */
    int nRemoved = 0;
    for (int pass = 0; pass < numToRemove; pass++) {
        int worstJobIdx = -1;
        int worstGain = INT_MAX;

        int prevNode = planeIdx;
        int currentNode = g.nodeState[prevNode].nextNode;
        while (currentNode != -1) {
            assert(g.adjMatrix[prevNode][currentNode].duration >= 0);

            int jobIdx = g.nodeInfo[currentNode].jobIdx;
            if (!mJobList[jobIdx].wasTaken()) {
                int gain = g.nodeInfo[currentNode].premium - g.adjMatrix[prevNode][currentNode].cost;
                if (gain < worstGain) {
                    worstGain = gain;
                    worstJobIdx = jobIdx;
                }
            }

            prevNode = currentNode;
            currentNode = g.nodeState[currentNode].nextNode;
        }

        if (worstJobIdx != -1) {
            /* remove all instances of jobs (freight jobs have multiple instances) */
            int currentNode = g.nodeState[planeIdx].nextNode;
            while (currentNode != -1) {
                int n = g.nodeState[currentNode].nextNode;
                if (worstJobIdx == g.nodeInfo[currentNode].jobIdx) {
                    removeNode(g, planeIdx, currentNode);
                }
                currentNode = n;
            }
            nRemoved++;
        }
    }

    printForPlane("runRemoveWorst() leaving", planeIdx, true);
    return nRemoved;
}

int BotPlaner::runPruneFreightJobs() {
    int nRemoved = 0;
    for (int i = mPlaneIdxSortedBySize.size() - 1; i >= 0; i--) {
        int planeIdx = mPlaneIdxSortedBySize[i];
        auto &planeState = mPlaneStates[planeIdx];
        auto &g = mGraphs[planeState.planeTypeId];

        printForPlane("runPruneFreightJobs() enter", planeIdx, true);

        /* remove superfluous instances of freight jobs */
        int currentNode = g.nodeState[planeIdx].nextNode;
        while (currentNode != -1) {
            int jobIdx = g.nodeInfo[currentNode].jobIdx;
            if (!mJobList[jobIdx].isFreight()) {
                continue;
            }

            int next = g.nodeState[currentNode].nextNode;
            if (mJobList[jobIdx].getOverscheduledTons() >= g.planeTypePassengers / 10) {
                removeNode(g, planeIdx, currentNode);
                nRemoved++;
            }
            currentNode = next;
        }
        printForPlane("runPruneFreightJobs() leaving", planeIdx, true);
    }
    return nRemoved;
}

bool BotPlaner::runAddBestNeighbor(int planeIdx, int choice) {
    printForPlane("runAddBestNeighbor() enter", planeIdx, true);

    int bestScore = 0;
    int bestNode = -1;
    int bestWhereToInsert = 0;

    auto &planeState = mPlaneStates[planeIdx];
    auto &g = mGraphs[planeState.planeTypeId];

    /* iterate over nodes and make room */
    int currentNode = planeIdx;
    bool first = true;
    while (true) {
        if (first) {
            first = false;
        } else {
            currentNode = g.nodeState[currentNode].nextNode;
        }
        if (currentNode < 0) {
            break;
        }

        int gap = makeRoom(g, currentNode, g.nodeState[currentNode].nextNode);
        if (gap == 0) {
            continue;
        }

        /* when is the plane available */
        auto currentTime = g.nodeState[currentNode].startTime;
        currentTime += g.nodeInfo[currentNode].duration;
        if (currentTime < planeState.availTime) {
            currentTime = planeState.availTime;
        }

        if (currentTime.getDate() > Sim.Date + kScheduleForNextDays) {
            continue;
        }

        int nodeToInsert = findBestNeighbor(g, currentNode, choice);
        if (nodeToInsert == -1) {
            continue;
        }

        int score = g.nodeInfo[nodeToInsert].premium - g.adjMatrix[currentNode][nodeToInsert].cost;
        int overnextNode = g.nodeState[currentNode].nextNode;
        if (overnextNode != -1) {
            score += (g.adjMatrix[currentNode][overnextNode].cost - g.adjMatrix[nodeToInsert][overnextNode].cost);
        }
        if (score > bestScore) {
            bestScore = score;
            bestNode = nodeToInsert;
            bestWhereToInsert = currentNode;
        }
    }

    if (bestNode != -1) {
        int gap = makeRoom(g, bestWhereToInsert, g.nodeState[bestWhereToInsert].nextNode);
        assert(gap > 0);
        insertNode(g, planeIdx, bestWhereToInsert, bestNode);

        printForPlane("runAddBestNeighbor() leaving", planeIdx, true);
        return true;
    }
    return false;
}

bool BotPlaner::runAddNodeToBestPlaneInner(int jobIdxToInsert) {
    int bestPlaneScore = 0;
    int bestPlaneIdx = -1;
    int bestWhereToInsert = 0;
    int bestNode = 0;

    int randOffset = getRandInt(0, mPlaneStates.size() - 1);
    for (int i = 0; i < mPlaneStates.size(); i++) {
        int planeIdx = (randOffset + i) % mPlaneStates.size();
        auto &planeState = mPlaneStates[planeIdx];
        auto &g = mGraphs[planeState.planeTypeId];

        printForPlane("runAddNodeToBestPlaneInner() enter", planeIdx, true);

        /* find unscheduled node instance for given job */
        int nodeToInsert = g.getNode(jobIdxToInsert);
        if (nodeToInsert == -1) {
            continue;
        }
        while (g.nodeState[nodeToInsert].cameFrom != -1 && g.nodeInfo[nodeToInsert].jobIdx == jobIdxToInsert) {
            nodeToInsert++;
        }
        if (g.nodeInfo[nodeToInsert].jobIdx != jobIdxToInsert) {
            redprintf("BotPlaner::runAddNodeToBestPlaneInner(): Not enough node instances for freight job: %ld", mJobList[jobIdxToInsert].getName().c_str());
            continue;
        }

        if (g.nodeInfo[nodeToInsert].premium <= 0) {
            continue;
        }

        /* iterate over nodes and make room */
        int currentNode = planeIdx;
        bool first = true;
        while (true) {
            if (first) {
                first = false;
            } else {
                currentNode = g.nodeState[currentNode].nextNode;
            }
            if (currentNode < 0) {
                break;
            }

            int gap = makeRoom(g, currentNode, g.nodeState[currentNode].nextNode);
            if (gap == 0) {
                continue;
            }

            /* when is the plane available */
            auto currentTime = g.nodeState[currentNode].startTime;
            currentTime += g.nodeInfo[currentNode].duration;
            if (currentTime < planeState.availTime) {
                currentTime = planeState.availTime;
            }

            if (currentTime.getDate() > Sim.Date + kScheduleForNextDays) {
                continue;
            }

            if (!canInsert(g, currentNode, nodeToInsert)) {
                continue;
            }

            int score = g.nodeInfo[nodeToInsert].premium - g.adjMatrix[currentNode][nodeToInsert].cost;
            int overnextNode = g.nodeState[currentNode].nextNode;
            if (overnextNode != -1) {
                score += (g.adjMatrix[currentNode][overnextNode].cost - g.adjMatrix[nodeToInsert][overnextNode].cost);
            }
            if (score > bestPlaneScore) {
                bestPlaneScore = score;
                bestPlaneIdx = planeIdx;
                bestWhereToInsert = currentNode;
                bestNode = nodeToInsert;
            }
        }
    }

    if (bestPlaneIdx != -1) {
        auto &planeState = mPlaneStates[bestPlaneIdx];
        auto &g = mGraphs[planeState.planeTypeId];

        int gap = makeRoom(g, bestWhereToInsert, g.nodeState[bestWhereToInsert].nextNode);
        assert(gap > 0);

        insertNode(g, bestPlaneIdx, bestWhereToInsert, bestNode);

        printForPlane("runAddNodeToBestPlaneInner() leave", bestPlaneIdx, true);
        return true;
    }
    return false;
}

bool BotPlaner::runAddNodeToBestPlane(int jobIdxToInsert) {
    const auto &job = mJobList[jobIdxToInsert];
    std::vector<std::vector<int>> backup(mPlaneStates.size());
    if (job.isFreight()) {
        for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
            savePath(planeIdx, backup[planeIdx]);
        }
    }

    while (!job.isFullyScheduled()) {
        if (!runAddNodeToBestPlaneInner(jobIdxToInsert)) {
            break;
        }
    }
    if (job.isFullyScheduled()) {
        return true;
    }
    if (job.isScheduled()) {
        assert(job.isFreight());

        /* roll back */
        for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
            killPath(planeIdx);
        }
        for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
            restorePath(planeIdx, backup[planeIdx]);
        }
        return false;
    }
    return false;
}

bool BotPlaner::algo(int64_t timeBudget) {
    timeBudget = 1000 * std::max((int64_t)1, timeBudget);
    auto t_begin = std::chrono::steady_clock::now();

    for (auto &g : mGraphs) {
        for (int n = 0; n < g.nPlanes; n++) {
            g.nodeState[n].startTime = mPlaneStates[n].availTime;
            g.nodeState[n].cameFrom = -1;
            g.nodeState[n].nextNode = -1;
        }
    }

    /* apply existing solution to graph and plane state */
    int oldGain = allPlaneGain();
    int overallBestGain = oldGain;
    std::vector<std::vector<int>> overallBestPath(mPlaneStates.size());
    applySolutionToGraph();
    for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
        savePath(planeIdx, overallBestPath[planeIdx]);
    }

    /* current best */
    int currentBestGain = allPlaneGain();
    std::vector<std::vector<int>> currentBestPath(mPlaneStates.size());
    for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
        savePath(planeIdx, currentBestPath[planeIdx]);
    }

    /* main algo */
    int temperature = kTempStart;
    while (temperature > 0) {
        for (int i = 0; i < mJobList.size(); i++) {
            assert(mJobList[i].isFullyScheduled() || !mJobList[i].isScheduled());
        }

        for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
            runRemoveWorst(planeIdx, kNumToRemove);
        }

        for (int i = 0; i < kNumToAdd; i++) {
            int added = 0;
            for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
                if (runAddBestNeighbor(planeIdx, getRandInt(0, 3))) {
                    added++;
                }
            }
            if (added == 0) {
                break;
            }
        }

        int numToAdd = kNumBestToAdd * mPlaneStates.size();
        for (int i = 0; i < mJobList.size() && (numToAdd > 0); i++) {
            if (mJobList[i].isScheduled()) {
                assert(mJobList[i].isFullyScheduled());
                continue;
            }
            if (getRandInt(0, 1) != 0) {
                continue;
            }
            if (runAddNodeToBestPlane(i)) {
                numToAdd--;
            }
        }

        runPruneFreightJobs();
        
        for (int i = 0; i < mJobList.size(); i++) {
            assert(mJobList[i].isFullyScheduled() || !mJobList[i].isScheduled());
        }

        int iterGain = allPlaneGain();
        int diff = iterGain - currentBestGain;
        if (!SA_accept(diff, temperature, getRandInt(1, 100))) {
            /* roll back */
            for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
                killPath(planeIdx);
            }
            for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
                restorePath(planeIdx, currentBestPath[planeIdx]);
            }
        } else {
            /* save current best solution */
            currentBestGain = iterGain;
            for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
                savePath(planeIdx, currentBestPath[planeIdx]);
            }

            if (iterGain > overallBestGain) {
                int test = 0;
                overallBestGain = iterGain;
                for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
                    savePath(planeIdx, overallBestPath[planeIdx]);
                    test += mPlaneStates[planeIdx].currentPremium - mPlaneStates[planeIdx].currentCost;
                }
                assert(test == overallBestGain);
            }
        }

        /* adjust temperature based on amount of time left */
        if (temperature == 1) {
            break;
        }
        auto t_end = std::chrono::steady_clock::now();
        auto delta = std::chrono::duration_cast<std::chrono::microseconds>(t_end - t_begin).count();
        int newTemperature = (kTempStep == 0) ? kTempStart - (kTempStart * delta / timeBudget) : temperature - kTempStep;
        temperature = std::min(temperature - 1, newTemperature);
        if (temperature < 1) {
            temperature = 1; /* ensure final greedy run */
        }

#ifdef PRINT_OVERALL
        hprintf("%f ms left, temp now %d. Current gain = %d (overall = %d)", (timeBudget - delta) / 1000.0, temperature, currentBestGain, overallBestGain);
#endif
    }

    /* restore best path */
    for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
        killPath(planeIdx);
    }

    /* generate solution */
    for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
        restorePath(planeIdx, overallBestPath[planeIdx]);
        genSolutionsFromGraph(planeIdx);
    }

    return (overallBestGain > oldGain);
}
#include "BotPlaner.h"

#include "compat_global.h"
#include "compat_misc.h"
#include "GameMechanic.h"

#include <algorithm>
#include <chrono>
#include <iostream>
#include <unordered_map>

// #define PRINT_DETAIL 1
// #define PRINT_OVERALL 1

const int kAvailTimeExtra = 2;
const int kDurationExtra = 1;
const int kScheduleForNextDays = 4;
const int64_t timeBudgetMS = 100;

inline constexpr int ceil_div(int a, int b) {
    assert(b != 0);
    return a / b + (a % b != 0);
}

inline bool canFlyThisJob(const CPlane &qPlane, int passengers, int distance, int duration) {
    if (passengers > qPlane.ptPassagiere) {
        return false;
    }
    if (distance > qPlane.ptReichweite * 1000) {
        return false;
    }
    if (duration >= 24) {
        return false;
    }
    return true;
}

inline std::pair<int, int> calcCostAndDuration(int startCity, int destCity, const CPlane &qPlane, bool emptyFlight, int *outDistance = nullptr) {
    assert(startCity >= 0 && startCity < Cities.AnzEntries());
    assert(destCity >= 0 && destCity < Cities.AnzEntries());
    /* needs to match CITIES::CalcFlugdauer() */
    SLONG distance = Cities.CalcDistance(startCity, destCity);
    SLONG duration = (distance / qPlane.ptGeschwindigkeit + 999) / 1000 + 1 + 2 - 2;
    if (duration < 2) {
        duration = 2;
    }

    /* needs to match CalculateFlightKerosin() */
    SLONG kerosene = distance / 1000            // weil Distanz in m übergeben wird
                     * qPlane.ptVerbrauch / 160 // Liter pro Barrel
                     / qPlane.ptGeschwindigkeit;

    /* needs to match CalculateFlightCostNoTank() */
    SLONG cost = kerosene * Sim.Kerosin;
    if (cost < 1000) {
        cost = 1000;
    }

    if (emptyFlight) {
        cost -= (qPlane.ptPassagiere * distance / 1000 / 40);
    }

    if (outDistance) {
        *outDistance = static_cast<int>(distance);
    }

    return {cost, duration};
}

BotPlaner::BotPlaner(PLAYER &player, const CPlanes &planes, JobOwner jobOwner, std::vector<int> intJobSource)
    : qPlayer(player), mJobOwner(jobOwner), mIntJobSource(std::move(intJobSource)), qPlanes(planes) {
    if (jobOwner == JobOwner::International) {
        for (const auto &i : mIntJobSource) {
            if (i < 0 || i >= AuslandsAuftraege.size()) {
                redprintf("BotPlaner::BotPlaner(): Invalid intJobSource given: %d", i);
                mJobOwner = JobOwner::Backlog;
            }
        }
        if (mIntJobSource.empty()) {
            redprintf("BotPlaner::BotPlaner(): No intJobSource given.");
            mJobOwner = JobOwner::Backlog;
        }
    } else if (jobOwner == JobOwner::InternationalFreight) {
        for (const auto &i : mIntJobSource) {
            if (i < 0 || i >= AuslandsFrachten.size()) {
                redprintf("BotPlaner::BotPlaner(): Invalid intJobSource given.");
                mJobOwner = JobOwner::BacklogFreight;
            }
        }
        if (mIntJobSource.empty()) {
            redprintf("BotPlaner::BotPlaner(): No intJobSource given.");
            mJobOwner = JobOwner::BacklogFreight;
        }
    } else {
        if (!mIntJobSource.empty()) {
            redprintf("BotPlaner::BotPlaner(): intJobSource does not need to be given for this job source.");
        }
    }
}

void BotPlaner::printGraph(const Graph &g) {
    std::cout << "digraph G {" << std::endl;
    for (int i = 0; i < g.nNodes; i++) {
        auto &curInfo = g.nodeInfo[i];

        std::cout << "node" << i << " [";
        if (i >= g.nPlanes) {
            auto &job = mJobList[curInfo.jobIdx];
            std::cout << "label=\"" << (LPCTSTR)Cities[job.getStartCity()].Kuerzel << " => " << (LPCTSTR)Cities[job.getDestCity()].Kuerzel << "\\n";
            // std::cout << "(" << job.Personen  << ", " << CalcDistance(job.VonCity, job.NachCity);
            // std::cout << ", P: " << job.Praemie << " $, F: " << job.Strafe << " $)\\n";
            std::cout << "earning " << curInfo.premium << " $, " << curInfo.duration << " hours\\n";
            std::cout << "earliest: " << Helper::getWeekday(curInfo.earliest) << ", latest " << Helper::getWeekday(curInfo.latest) << "\\n";
            std::cout << "\"";
        } else {
            const auto &planeState = mPlaneStates[i];
            const auto &qPlane = qPlanes[planeState.planeId];
            std::cout << "label=\"start for " << qPlane.Name << "\",shape=Mdiamond";
        }
        std::cout << "];" << std::endl;
    }
    for (int i = 0; i < g.nNodes; i++) {
        auto &curInfo = g.nodeInfo[i];
        for (int j = 0; j < g.nNodes; j++) {
            if (g.adjMatrix[i][j].cost < 0) {
                continue;
            }
            std::cout << "node" << i << " -> "
                      << "node" << j << " [";
            std::cout << "label=\"" << g.adjMatrix[i][j].cost << " $, " << g.adjMatrix[i][j].duration << " h\"";
            for (int n = 0; n < 3 && n < curInfo.bestNeighbors.size(); n++) {
                if (curInfo.bestNeighbors[n] == j) {
                    std::cout << ", penwidth=" << (8 - 2 * n);
                    break;
                }
            }
            std::cout << "];" << std::endl;
        }
    }
    std::cout << "}" << std::endl;
}

void BotPlaner::collectAllFlightJobs(const std::vector<int> &planeIds) {
    mJobList.clear();
    std::vector<JobSource> sources;
    if (mJobOwner == JobOwner::TravelAgency) {
        sources.emplace_back(&ReisebueroAuftraege, mJobOwner);
    } else if (mJobOwner == JobOwner::LastMinute) {
        sources.emplace_back(&LastMinuteAuftraege, mJobOwner);
    } else if (mJobOwner == JobOwner::Freight) {
        sources.emplace_back(&gFrachten, mJobOwner);
    } else if (mJobOwner == JobOwner::International) {
        for (const auto &i : mIntJobSource) {
            sources.emplace_back(&AuslandsAuftraege[i], mJobOwner);
            sources.back().sourceId = i;
        }
    } else if (mJobOwner == JobOwner::InternationalFreight) {
        for (const auto &i : mIntJobSource) {
            sources.emplace_back(&AuslandsFrachten[i], mJobOwner);
            sources.back().sourceId = i;
        }
    }

    /* jobs already in planer */
    sources.emplace_back(&qPlayer.Auftraege, JobOwner::Backlog);

    /* freight jobs already in planer */
    sources.emplace_back(&qPlayer.Frachten, JobOwner::BacklogFreight);

    /* create list of open jobs */
    for (const auto &source : sources) {
        /* job source B: Jobs */
        for (int i = 0; source.jobs && i < source.jobs->AnzEntries(); i++) {
            if (source.jobs->IsInAlbum(i) == 0) {
                continue;
            }
            const auto &job = source.jobs->at(i);
            if ((job.VonCity == job.NachCity) || (job.InPlan != 0) || (job.Praemie < 0)) {
                continue;
            }
            if (job.Date <= Sim.Date + kScheduleForNextDays) {
                mJobList.emplace_back(source.jobs->GetIdFromIndex(i), source.sourceId, job, source.owner);
                mJobList.back().score = job.Praemie;
                mJobList.back().score += mDistanceFactor * Cities.CalcDistance(job.VonCity, job.NachCity);
                mJobList.back().score += mPassengerFactor * job.Personen;
                mJobList.back().score += mUhrigBonus * job.bUhrigFlight;
                mJobList.back().score += mConstBonus;
            }
        }
        /* job source B: Freight */
        for (int i = 0; source.freight && i < source.freight->AnzEntries(); i++) {
            if (source.freight->IsInAlbum(i) == 0) {
                continue;
            }
            const auto &job = source.freight->at(i);
            if ((job.VonCity == job.NachCity) || (job.InPlan != 0) || (job.Praemie < 0)) {
                continue;
            }
            if (job.Date <= Sim.Date + kScheduleForNextDays) {
                mJobList.emplace_back(source.freight->GetIdFromIndex(i), source.sourceId, job, source.owner);
                mJobList.back().score = job.Praemie;
                mJobList.back().score += mDistanceFactor * Cities.CalcDistance(job.VonCity, job.NachCity);
                mJobList.back().score += mConstBonus;
            }
        }
    }

    /* add jobs that will be re-planned */
    for (auto i : planeIds) {
        const auto &qFlightPlan = qPlanes[i].Flugplan.Flug;
        for (int c = qFlightPlan.AnzEntries() - 1; c >= 0; c--) {
            const auto &qFPE = qFlightPlan[c];
            if (PlaneTime{qFPE.Startdate, qFPE.Startzeit} < mScheduleFromTime) {
                continue;
            }
            if (qFPE.ObjectType == 2) {
                const auto &job = qPlayer.Auftraege[qFPE.ObjectId];
                mJobList.emplace_back(qFPE.ObjectId, -1, job, JobOwner::Planned);
                mJobList.back().score = job.Praemie;
            } else if (qFPE.ObjectType == 4) {
                const auto &job = qPlayer.Frachten[qFPE.ObjectId];
                mJobList.emplace_back(qFPE.ObjectId, -1, job, JobOwner::PlannedFreight);
                mJobList.back().score = job.Praemie;
            }
        }
    }

    /* sort list of jobs */
    std::sort(mJobList.begin(), mJobList.end(), [](const FlightJob &a, const FlightJob &b) {
        if (a.wasTaken() != b.wasTaken()) {
            return a.wasTaken();
        }
        return a.score > b.score;
    });

    for (int i = 0; i < mJobList.size(); i++) {
        if (mJobList[i].owner == JobOwner::Planned) {
            mExistingJobsById[mJobList[i].id] = i;
        }
        if (mJobList[i].owner == JobOwner::PlannedFreight) {
            mExistingFreightJobsById[mJobList[i].id] = i;
        }
    }
}

void BotPlaner::findPlaneTypes() {
    int nPlaneTypes = 0;
    std::unordered_map<int, int> mapOldType2NewType;
    for (auto &planeState : mPlaneStates) {
        const auto &qPlane = qPlanes[planeState.planeId];
        if (qPlane.TypeId == -1) {
            planeState.planeTypeId = nPlaneTypes++;
            mPlaneTypeToPlane.push_back(&qPlane);
            continue;
        }
        if (mapOldType2NewType.end() == mapOldType2NewType.find(qPlane.TypeId)) {
            mapOldType2NewType[qPlane.TypeId] = nPlaneTypes++;
            mPlaneTypeToPlane.push_back(&qPlane);
        }
        planeState.planeTypeId = mapOldType2NewType[qPlane.TypeId];
    }
    assert(mPlaneTypeToPlane.size() == nPlaneTypes);

#ifdef PRINT_DETAIL
    std::cout << "There are " << mPlaneStates.size() << " planes of " << mPlaneTypeToPlane.size() << " types" << std::endl;
#endif
}

std::vector<Graph> BotPlaner::prepareGraph() {
    int nPlanes = mPlaneStates.size();
    int nPlaneTypes = mPlaneTypeToPlane.size();

    /* prepare graph */
    std::vector<Graph> graphs;
    graphs.reserve(nPlaneTypes);
    for (int pt = 0; pt < nPlaneTypes; pt++) {
        const auto *plane = mPlaneTypeToPlane[pt];
        graphs.emplace_back(nPlanes, plane->ptPassagiere);
        auto &g = graphs.back();

        /* nodes for jobs */
        for (int jobIdx = 0; jobIdx < mJobList.size(); jobIdx++) {
            const auto &job = mJobList[jobIdx];
            int startCity = Cities.find(job.getStartCity());
            int destCity = Cities.find(job.getDestCity());

            int cost = 0;
            int duration = 0;
            int distance = 0;
            std::tie(cost, duration) = calcCostAndDuration(startCity, destCity, *plane, false, &distance);

            int numRequired = 1;
            if (job.isFreight()) {
                numRequired = ceil_div(job.getTons(), plane->ptPassagiere / 10);
            }

            if (canFlyThisJob(*plane, job.getPersonen(), distance, duration)) {
                while (numRequired-- > 0) {
                    int node = g.addNode(jobIdx);
                    auto &qNodeInfo = g.nodeInfo[node];

                    qNodeInfo.jobIdx = jobIdx;
                    qNodeInfo.earliest = job.getDate();
                    qNodeInfo.latest = job.getBisDate();
                    qNodeInfo.premium = job.score - cost;
                    qNodeInfo.duration = duration + kDurationExtra;
                }
            }
        }

        /* edges */
        for (int i = 0; i < g.nNodes; i++) {
            std::vector<std::pair<int, int>> neighborList;
            neighborList.reserve(g.nNodes);
            for (int j = nPlanes; j < g.nNodes; j++) {
                if (i == j) {
                    continue; /* self edge only for freight */
                }

                const auto &destJob = mJobList[g.nodeInfo[j].jobIdx];
                int startCity = (i >= nPlanes) ? mJobList[g.nodeInfo[i].jobIdx].getDestCity() : mPlaneStates[i].startCity;
                int destCity = destJob.getStartCity();
                startCity = Cities.find(startCity);
                destCity = Cities.find(destCity);
                if (startCity != destCity) {
                    std::tie(g.adjMatrix[i][j].cost, g.adjMatrix[i][j].duration) = calcCostAndDuration(startCity, destCity, *plane, true);
                    g.adjMatrix[i][j].duration += kDurationExtra;
                } else {
                    g.adjMatrix[i][j].cost = 0;
                    g.adjMatrix[i][j].duration = 0;
                }

                if (kNumToAdd == 0 || destJob.isFreight()) {
                    continue; /* we are not using the algo that utilizes bestNeighbors */
                }

                if (g.nodeInfo[j].premium <= 0) {
                    continue; /* job has no premium (after deducting flight cost) */
                }
                if (g.nodeInfo[i].earliest > g.nodeInfo[j].latest) {
                    continue; /* not possible because date constraints */
                }
                neighborList.emplace_back(j, g.nodeInfo[j].premium - g.adjMatrix[i][j].cost);
            }

            std::sort(neighborList.begin(), neighborList.end(), [](const std::pair<int, int> &a, const std::pair<int, int> &b) { return a.second > b.second; });
            for (const auto &n : neighborList) {
                g.nodeInfo[i].bestNeighbors.push_back(n.first);
            }
        }
#ifdef PRINT_DETAIL
        printGraph(graphs[pt]);
#endif
    }
    return graphs;
}

bool BotPlaner::takeJobs(Solution &currentSolution) {
    bool ok = true;
    for (auto &jobScheduled : currentSolution.jobs) {
        auto &job = mJobList[jobScheduled.jobIdx];
        if (!job.isScheduled()) {
            continue;
        }

        /* take jobs that have not been taken yet */
        if (!job.wasTaken()) {
            int outAuftragsId = -1;
            switch (job.owner) {
            case JobOwner::TravelAgency:
                GameMechanic::takeFlightJob(qPlayer, job.id, outAuftragsId);
                break;
            case JobOwner::LastMinute:
                GameMechanic::takeLastMinuteJob(qPlayer, job.id, outAuftragsId);
                break;
            case JobOwner::Freight:
                GameMechanic::takeFreightJob(qPlayer, job.id, outAuftragsId);
                break;
            case JobOwner::International:
                assert(job.sourceId != -1);
                GameMechanic::takeInternationalFlightJob(qPlayer, job.sourceId, job.id, outAuftragsId);
                break;
            case JobOwner::InternationalFreight:
                assert(job.sourceId != -1);
                GameMechanic::takeInternationalFreightJob(qPlayer, job.sourceId, job.id, outAuftragsId);
                break;
            default:
                redprintf("BotPlaner::takeJobs(): Unknown job source: %ld", job.owner);
                return false;
            }

            if (outAuftragsId < 0) {
                redprintf("BotPlaner::takeJobs(): GameMechanic returned error when trying to take job!");
                ok = false;
                continue;
            }
            job.id = outAuftragsId;
            if (job.isFreight()) {
                job.owner = JobOwner::BacklogFreight;
            } else {
                job.owner = JobOwner::Backlog;
            }
        }
        jobScheduled.objectId = job.id;
    }
    return ok;
}

bool BotPlaner::applySolutionForPlane(PLAYER &qPlayer, int planeId, const BotPlaner::Solution &solution) {
    const auto &qPlanes = qPlayer.Planes;
    if (planeId < 0x1000000 || !qPlanes.IsInAlbum(planeId)) {
        redprintf("BotPlaner::applySolutionForPlane(): Skipping invalid plane: %d", planeId);
        return false;
    }

    std::unordered_map<int, JobScheduled> jobHash;
    std::unordered_map<int, std::vector<JobScheduled>> freightHash;
    for (auto &iter : solution.jobs) {
        const auto startTime = iter.start;

        /* plan taken jobs */
        if (!iter.bIsFreight) {
            jobHash[iter.objectId] = iter;
            if (!qPlayer.Auftraege.IsInAlbum(iter.objectId)) {
                redprintf("BotPlaner::applySolutionForPlane(): Skipping invalid job: %d", iter.objectId);
                continue;
            }
            const auto &auftrag = qPlayer.Auftraege[iter.objectId];
            if (!GameMechanic::planFlightJob(qPlayer, planeId, iter.objectId, startTime.getDate(), startTime.getHour())) {
                redprintf("BotPlaner::applySolutionForPlane(): GameMechanic::planFlightJob returned error!");
                redprintf("Tried to schedule %s at %s %ld", Helper::getJobName(auftrag).c_str(), Helper::getWeekday(startTime.getDate()).c_str(),
                          startTime.getHour());
            }
        } else {
            freightHash[iter.objectId].push_back(iter);
            if (!qPlayer.Frachten.IsInAlbum(iter.objectId)) {
                redprintf("BotPlaner::applySolutionForPlane(): Skipping invalid freight job: %d", iter.objectId);
                continue;
            }
            const auto &auftrag = qPlayer.Frachten[iter.objectId];
            if (!GameMechanic::planFreightJob(qPlayer, planeId, iter.objectId, startTime.getDate(), startTime.getHour())) {
                redprintf("BotPlaner::applySolutionForPlane(): GameMechanic::planFreightJob returned error!");
                redprintf("Tried to schedule %s at %s %ld", Helper::getFreightName(auftrag).c_str(), Helper::getWeekday(startTime.getDate()).c_str(),
                          startTime.getHour());
            }
        }
    }

    /* sort instances of freight jobs */
    for (auto &iter : freightHash) {
        std::sort(iter.second.begin(), iter.second.end(), [](const JobScheduled &a, const JobScheduled &b) { return a.start > b.start; });
    }

    /* check flight time */
    bool ok = true;
    const auto &qFlightPlan = qPlanes[planeId].Flugplan.Flug;
    for (SLONG d = 0; d < qFlightPlan.AnzEntries(); d++) {
        const auto &qFPE = qFlightPlan[d];
        if (qFPE.ObjectType != 2 && qFPE.ObjectType != 4) {
            continue;
        }
        bool isFreight = (qFPE.ObjectType == 4);

        JobScheduled iter;
        if (isFreight) {
            if (freightHash.find(qFPE.ObjectId) == freightHash.end()) {
                continue;
            }
            if (freightHash[qFPE.ObjectId].empty()) {
                redprintf("BotPlaner::applySolutionForPlane(): Plane %s, schedule entry %ld: Too many instances of freight job %s scheduled",
                          (LPCTSTR)qPlanes[planeId].Name, d, Helper::getFreightName(qPlayer.Frachten[iter.objectId]).c_str());
                continue;
            }
            iter = freightHash[qFPE.ObjectId].back();
            freightHash[qFPE.ObjectId].pop_back();
        } else {
            if (jobHash.find(qFPE.ObjectId) == jobHash.end()) {
                continue;
            }
            iter = jobHash[qFPE.ObjectId];
            jobHash.erase(qFPE.ObjectId);
        }

        const auto strJob = isFreight ? Helper::getFreightName(qPlayer.Frachten[iter.objectId]) : Helper::getJobName(qPlayer.Auftraege[iter.objectId]);
        const auto startTime = iter.start;
        const auto endTime = iter.end - kDurationExtra;

        if (PlaneTime(qFPE.Startdate, qFPE.Startzeit) != startTime) {
            redprintf("BotPlaner::applySolutionForPlane(): Plane %s, schedule entry %ld: GameMechanic scheduled job (%s) at different start time (%s %d "
                      "instead of %s %d)!",
                      (LPCTSTR)qPlanes[planeId].Name, d, strJob.c_str(), (LPCTSTR)Helper::getWeekday(qFPE.Startdate), qFPE.Startzeit,
                      (LPCTSTR)Helper::getWeekday(startTime.getDate()), startTime.getHour());
            ok = false;
        }
        if (PlaneTime(qFPE.Landedate, qFPE.Landezeit) != endTime) {
            redprintf("BotPlaner::applySolutionForPlane(): Plane %s, schedule entry %ld: GameMechanic scheduled job (%s) with different landing time (%s %d "
                      "instead of %s %d)!",
                      (LPCTSTR)qPlanes[planeId].Name, d, strJob.c_str(), (LPCTSTR)Helper::getWeekday(qFPE.Landedate), qFPE.Landezeit,
                      (LPCTSTR)Helper::getWeekday(endTime.getDate()), endTime.getHour());
            ok = false;
        }
    }

    /* check for jobs that have not been scheduled */
    for (const auto &iter : jobHash) {
        const auto strJob = Helper::getJobName(qPlayer.Auftraege[iter.second.objectId]);
        redprintf("BotPlaner::applySolutionForPlane(): Did not find job %s in flight plan!", strJob.c_str());
        ok = false;
    }
    for (const auto &iter : freightHash) {
        if (!iter.second.empty()) {
            const auto strJob = Helper::getFreightName(qPlayer.Frachten[iter.second.front().objectId]);
            redprintf("BotPlaner::applySolutionForPlane(): Not enough instances of freight job %s in flight plan (%ld missing)!", strJob.c_str(),
                      iter.second.size());
            ok = false;
        }
    }

    return ok;
}

BotPlaner::SolutionList BotPlaner::planFlights(const std::vector<int> &planeIdsInput, int extraBufferTime) {
    auto t_begin = std::chrono::steady_clock::now();

    if (mDistanceFactor > 0) {
        hprintf("BotPlaner::planFlights(): Using mDistanceFactor = %ld", mDistanceFactor);
    }
    if (mPassengerFactor > 0) {
        hprintf("BotPlaner::planFlights(): Using mPassengerFactor = %ld", mPassengerFactor);
    }
    if (mUhrigBonus > 0) {
        hprintf("BotPlaner::planFlights(): Using mUhrigBonus = %ld", mUhrigBonus);
    }
    if (mConstBonus > 0) {
        hprintf("BotPlaner::planFlights(): Using mConstBonus = %ld", mConstBonus);
    }

#ifdef PRINT_DETAIL
    hprintf("BotPlaner::planFlights(): Current time: %d", Sim.GetHour());
#endif
    mScheduleFromTime = {Sim.Date, Sim.GetHour() + extraBufferTime};

    /* find valid plane IDs */
    std::vector<int> planeIds;
    for (auto i : planeIdsInput) {
        if (qPlanes.IsInAlbum(i) != 0) {
            planeIds.push_back(i);
        }
    }

    /* prepare list of jobs */
    collectAllFlightJobs(planeIds);

    /* statistics of existing jobs */
    int nPreviouslyOwned = 0;
    int nNewJobs = 0;
    for (const auto &job : mJobList) {
        if (job.wasTaken()) {
            nPreviouslyOwned++;
        } else {
            nNewJobs++;
        }
    }

    /* prepare list of planes */
    mPlaneStates.clear();
    mPlaneStates.reserve(planeIds.size());
    for (auto i : planeIds) {
        assert(i >= 0x1000000 && qPlanes.IsInAlbum(i));

        mPlaneStates.push_back({});
        auto &planeState = mPlaneStates.back();
        planeState.planeId = i;

        /* determine when and where the plane will be available */
        std::tie(planeState.availTime, planeState.startCity) = Helper::getPlaneAvailableTimeLoc(qPlanes[i], mScheduleFromTime, mScheduleFromTime);
        planeState.startCity = Cities.find(planeState.startCity);
        assert(planeState.startCity >= 0 && planeState.startCity < Cities.AnzEntries());
#ifdef PRINT_DETAIL
        Helper::checkPlaneSchedule(qPlayer, i, false);
        hprintf("BotPlaner::planFlights(): After %s %ld: Plane %s is in %s @ %s %d", (LPCTSTR)Helper::getWeekday(mScheduleFromTime.getDate()),
                mScheduleFromTime.getHour(), (LPCTSTR)qPlanes[i].Name, (LPCTSTR)Cities[planeState.startCity].Kuerzel,
                (LPCTSTR)Helper::getWeekday(planeState.availTime.getDate()), planeState.availTime.getHour());
#endif
    }
    
    /* sort by carrying capacity, smallest first */
    mPlaneIdxSortedBySize.clear();
    mPlaneIdxSortedBySize.reserve(planeIds.size());
    for (int i = 0; i < mPlaneStates.size(); i++) {
        mPlaneIdxSortedBySize.push_back(i);
    }
    std::sort(mPlaneIdxSortedBySize.begin(), mPlaneIdxSortedBySize.end(), [&](int a, int b) {
                return qPlanes[mPlaneStates[a].planeId].ptPassagiere < qPlanes[mPlaneStates[b].planeId].ptPassagiere; });

    /* find number of unique plane types */
    findPlaneTypes();

    /* prepare graph */
    mGraphs = prepareGraph();

    /* start algo */
    auto t_current = std::chrono::steady_clock::now();
    auto diff = std::chrono::duration_cast<std::chrono::milliseconds>(t_current - t_begin).count();
    bool improved = algo(timeBudgetMS - diff);

    /* check statistics */
    int nPreviouslyOwnedScheduled = 0;
    int nNewJobsScheduled = 0;
    for (const auto &job : mJobList) {
        if (!job.isScheduled()) {
            continue;
        }
        if (job.wasTaken()) {
            nPreviouslyOwnedScheduled++;
        } else {
            nNewJobsScheduled++;
        }
    }

#ifdef PRINT_OVERALL
    hprintf("Scheduled %d out of %d existing jobs.", nPreviouslyOwnedScheduled, nPreviouslyOwned);
    hprintf("Scheduled %d out of %d new jobs.", nNewJobsScheduled, nNewJobs);
#endif

#ifdef PRINT_OVERALL
    auto t_end = std::chrono::steady_clock::now();
    auto delta = std::chrono::duration_cast<std::chrono::milliseconds>(t_end - t_begin).count();
    hprintf("Elapsed time in total: %lld ms", delta);
#endif

    if (!improved) {
        hprintf("Scheduling algo did not improve anything, returning empty solution.");
        return {};
    }

    /* now take all jobs */
    for (auto &planeState : mPlaneStates) {
        takeJobs(planeState.currentSolution);
    }

    SolutionList list;
    for (const auto &plane : mPlaneStates) {
        list.emplace_back(std::move(plane.currentSolution));
    }
    return list;
}

bool BotPlaner::applySolution(PLAYER &qPlayer, const SolutionList &solutions) {
    /* kill existing flight plans */
    for (const auto &solution : solutions) {
        int planeId = solution.planeId;
        auto time = solution.scheduleFromTime;
        if (!GameMechanic::killFlightPlanFrom(qPlayer, planeId, time.getDate(), time.getHour())) {
            return false;
        }
    }

    /* apply solution */
    Helper::ScheduleInfo overallInfo;
    SLONG totalDiff = 0;
    for (const auto &solution : solutions) {
        int planeId = solution.planeId;

        auto oldInfo = Helper::calculateScheduleInfo(qPlayer, planeId);
        applySolutionForPlane(qPlayer, planeId, solution);

        auto newInfo = Helper::calculateScheduleInfo(qPlayer, planeId);
        overallInfo += newInfo;
        SLONG diff = newInfo.gain - oldInfo.gain;
        totalDiff += diff;

#ifdef PRINT_DETAIL
        Helper::checkPlaneSchedule(qPlayer, planeId, false);
        if (diff > 0) {
            hprintf("%s: Improved gain: %d => %d (+%d)", (LPCTSTR)qPlayer.Planes[planeId].Name, oldInfo.gain, newInfo.gain, diff);
        } else {
            hprintf("%s: Gain did not improve: %d => %d (%d)", (LPCTSTR)qPlayer.Planes[planeId].Name, oldInfo.gain, newInfo.gain, diff);
        }
#endif
    }

#ifdef PRINT_DETAIL
    if (totalDiff > 0) {
        hprintf("Total gain improved: %s $ (+%s $)", Insert1000erDots(overallInfo.gain).c_str(), Insert1000erDots(totalDiff).c_str());
    } else if (totalDiff == 0) {
        hprintf("Total gain did not change: %s $", Insert1000erDots(overallInfo.gain).c_str());
    } else {
        hprintf("Total gain got worse: %s $ (%s $)", Insert1000erDots(overallInfo.gain).c_str(), Insert1000erDots(totalDiff).c_str());
    }
#endif

#ifdef PRINT_OVERALL
    overallInfo.printDetails();
#endif

    return true;
}
#ifndef BOT_PLANER_H_
#define BOT_PLANER_H_

#include "BotHelper.h"
#include "compat.h"

#include <cassert>
#include <climits>
#include <deque>
#include <random>
#include <string>
#include <unordered_map>
#include <vector>

extern const int kAvailTimeExtra;
extern const int kDurationExtra;
extern const int kScheduleForNextDays;

extern int kNumToAdd;
extern int kNumBestToAdd;
extern int kNumToRemove;
extern int kTempStart;
extern int kTempStep;

class Graph {
  public:
    struct Node {
        int jobIdx{-1};
        int premium{0};
        int duration{0};
        int earliest{0};
        int latest{INT_MAX};
        std::vector<int> bestNeighbors;
    };

    struct Edge {
        int cost{-1};
        int duration{-1};
    };

    struct NodeState {
        PlaneTime startTime{};
        int cameFrom{-1};
        int nextNode{-1};
    };

    Graph(int numPlanes, int ptPass) : nPlanes(numPlanes), nNodes(numPlanes), planeTypePassengers(ptPass) { resize(); }

    int addNode(int jobId) {
        if (mapJobIdToNode.find(jobId) == mapJobIdToNode.end()) {
            mapJobIdToNode[jobId] = nNodes;
        }
        nNodes++;
        resize();
        return (nNodes - 1);
    }

    void resize() {
        nodeInfo.resize(nNodes);
        nodeState.resize(nNodes);
        adjMatrix.resize(nNodes);
        for (int i = 0; i < nNodes; i++) {
            adjMatrix[i].resize(nNodes);
        }
    }

    void resetNodes() {
        for (int i = 0; i < nNodes; i++) {
            nodeState[i] = {};
        }
    }

    inline int getNode(int jobId) const {
        auto it = mapJobIdToNode.find(jobId);
        return (it != mapJobIdToNode.end()) ? it->second : -1;
    }

    int nPlanes{0};
    int nNodes{0};
    int planeTypePassengers{0};
    std::vector<Node> nodeInfo;
    std::vector<NodeState> nodeState;
    std::vector<std::vector<Edge>> adjMatrix;

    std::unordered_map<int, int> mapJobIdToNode;
};

class BotPlaner {
  public:
    enum class JobOwner { Planned, PlannedFreight, Backlog, BacklogFreight, TravelAgency, LastMinute, Freight, International, InternationalFreight };
    struct JobScheduled {
        JobScheduled() = default;
        JobScheduled(int idx, PlaneTime a, PlaneTime b) : jobIdx(idx), start(a), end(b) {}
        int jobIdx{-1};
        int objectId{-1};
        bool bIsFreight{false};
        PlaneTime start;
        PlaneTime end;
    };
    struct Solution {
        Solution() = default;
        Solution(int p) : totalPremium(p) {}
        std::deque<JobScheduled> jobs;
        int totalPremium{0};
        int planeId{-1};
        PlaneTime scheduleFromTime;
    };
    using SolutionList = std::vector<BotPlaner::Solution>;

    BotPlaner() = default;
    BotPlaner(PLAYER &player, const CPlanes &planes, JobOwner jobOwner, std::vector<int> intJobSource);

    /* premium weighting factors */
    void setDistanceFactor(SLONG val) { mDistanceFactor = val; }
    void setPassengerFactor(SLONG val) { mPassengerFactor = val; }
    void setUhrigBonus(SLONG val) { mUhrigBonus = val; }
    void setConstBonus(SLONG val) { mConstBonus = val; }

    SolutionList planFlights(const std::vector<int> &planeIdsInput, int extraBufferTime);
    static bool applySolution(PLAYER &qPlayer, const SolutionList &solutions);

  private:
    struct PlaneState {
        /* static data */
        int planeId{-1};
        int planeTypeId{-1};
        int startCity{-1};
        PlaneTime availTime{};
        Solution currentSolution{};
        int numNodes{0};
        int currentPremium{0};
        int currentCost{0};
    };

    class FlightJob {
      public:
        FlightJob(int i, int j, CAuftrag a, JobOwner o) : id(i), sourceId(j), owner(o), auftrag(a) { assert(i >= 0x1000000); }
        FlightJob(int i, int j, CFracht a, JobOwner o) : id(i), sourceId(j), owner(o), fracht(a) {
            assert(i >= 0x1000000);
            numStillNeeded = fracht.Tons;
        }
        inline bool wasTaken() const {
            return owner == JobOwner::Planned || owner == JobOwner::PlannedFreight || owner == JobOwner::Backlog || owner == JobOwner::BacklogFreight;
        }
        inline bool isFreight() const {
            return owner == JobOwner::PlannedFreight || owner == JobOwner::Freight || owner == JobOwner::InternationalFreight ||
                   owner == JobOwner::BacklogFreight;
        }
        inline int getStartCity() const { return isFreight() ? fracht.VonCity : auftrag.VonCity; }
        inline int getDestCity() const { return isFreight() ? fracht.NachCity : auftrag.NachCity; }
        inline int getDate() const { return isFreight() ? fracht.Date : auftrag.Date; }
        inline int getBisDate() const { return isFreight() ? fracht.BisDate : auftrag.BisDate; }
        inline int getPersonen() const { return isFreight() ? 0 : auftrag.Personen; }
        inline int getTons() const { return isFreight() ? fracht.Tons : 0; }
        inline int getOverscheduledTons() const { return (isFreight() && numStillNeeded < 0) ? (-numStillNeeded) : 0; }
        inline bool isScheduled() const { return isFreight() ? (numStillNeeded < fracht.Tons) : (numStillNeeded == 0); }
        inline bool isFullyScheduled() const { return (numStillNeeded <= 0); }
        inline void schedule(int passenger) {
            if (isFreight()) {
                // assert(numStillNeeded > 0);
                numStillNeeded -= passenger / 10;
            } else {
                assert(numStillNeeded == 1);
                numStillNeeded = 0;
            }
        }
        inline void unschedule(int passenger) {
            if (isFreight()) {
                numStillNeeded += passenger / 10;
                assert(numStillNeeded <= fracht.Tons);
            } else {
                assert(numStillNeeded == 0);
                numStillNeeded = 1;
            }
        }
        std::string getName() const { return isFreight() ? Helper::getFreightName(fracht) : Helper::getJobName(auftrag); }

        int id{};
        int sourceId{-1};
        JobOwner owner;
        SLONG score{};

      private:
        CAuftrag auftrag;
        CFracht fracht;
        int numStillNeeded{1};
    };

    struct JobSource {
        JobSource(CAuftraege *ptr, JobOwner o) : jobs(ptr), owner(o) {}
        JobSource(CFrachten *ptr, JobOwner o) : freight(ptr), owner(o) {}
        CAuftraege *jobs{nullptr};
        CFrachten *freight{nullptr};
        int sourceId{-1};
        JobOwner owner{JobOwner::Backlog};
    };

    void printGraph(const Graph &g);

    /* preparation */
    void findPlaneTypes();
    void collectAllFlightJobs(const std::vector<int> &planeIds);
    std::vector<Graph> prepareGraph();

    /* in BotPlanerAlgo.cpp */
    inline int allPlaneGain() {
        int iterGain = 0;
        for (int planeIdx = 0; planeIdx < mPlaneStates.size(); planeIdx++) {
            iterGain += mPlaneStates[planeIdx].currentPremium - mPlaneStates[planeIdx].currentCost;
        }
        return iterGain;
    }
    void printForPlane(const char *txt, int planeIdx, bool printOnErrorOnly);
    void savePath(int planeIdx, std::vector<int> &path) const;
    void restorePath(int planeIdx, const std::vector<int> &path);
    void killPath(int planeIdx);
    void printNodeInfo(const Graph &g, int nodeIdx) const;
    bool shiftLeft(Graph &g, int nodeToShift, int shiftT, bool commit);
    bool shiftRight(Graph &g, int nodeToShift, int shiftT, bool commit);
    int makeRoom(Graph &g, int nodeToMoveLeft, int nodeToMoveRight);
    void genSolutionsFromGraph(int planeIdx);
    void applySolutionToGraph();
    bool canInsert(const Graph &g, int currentNode, int nextNode) const;
    int findBestNeighbor(const Graph &g, int currentNode, int choice) const;
    void insertNode(Graph &g, int planeIdx, int currentNode, int nextNode);
    void removeNode(Graph &g, int planeIdx, int currentNode);
    int runRemoveWorst(int planeIdx, int numToRemove);
    int runPruneFreightJobs();
    bool runAddBestNeighbor(int planeIdx, int choice);
    bool runAddNodeToBestPlaneInner(int jobIdxToInsert);
    bool runAddNodeToBestPlane(int jobIdxToInsert);
    bool algo(int64_t timeBudget);

    /* apply solution */
    bool takeJobs(Solution &currentSolution);
    static bool applySolutionForPlane(PLAYER &qPlayer, int planeId, const BotPlaner::Solution &solution);

    /* randomness */
    inline int getRandInt(int min, int max) {
        std::uniform_int_distribution<int> dist(min, max);
        return dist(mMT);
    }

    PLAYER &qPlayer;
    JobOwner mJobOwner;
    std::vector<int> mIntJobSource;
    const CPlanes &qPlanes;
    PlaneTime mScheduleFromTime;

    /* premium weighting factors */
    SLONG mDistanceFactor{0};
    SLONG mPassengerFactor{0};
    SLONG mUhrigBonus{0};
    SLONG mConstBonus{0};

    /* state */
    std::vector<const CPlane *> mPlaneTypeToPlane;
    std::vector<FlightJob> mJobList;
    std::unordered_map<int, int> mExistingJobsById;
    std::unordered_map<int, int> mExistingFreightJobsById;
    std::vector<PlaneState> mPlaneStates;
    std::vector<int> mPlaneIdxSortedBySize;
    std::vector<Graph> mGraphs;

    /* randomness source */
    std::random_device mRD;
    std::mt19937 mMT{mRD()};
};

#endif // BOT_PLANER_H_
#include "BotHelper.h"
#include "BotPlaner.h"
#include "compat_global.h"
#include "compat_misc.h"
#include "GameMechanic.h"

#include <iostream>

static const int numAveraged = 5;

void findBestPlaneTypes();
int64_t run(int numPasses);
int64_t _run(int numPasses, const std::vector<int> &planeIds);
int64_t benchmark(int numPasses);

void findBestPlaneTypes() {
    std::vector<int> bestPlaneTypes;
    for (int i = 0; i < 10; i++) {
        int64_t bestGain = 0;
        int bestType = -1;
        for (int newType = 100; newType <= 126; newType++) {
            TEAKRAND rand;
            rand.SRandTime();
            Init(rand.Rand(30, 100));

            if (!PlaneTypes.IsInAlbum(newType + 0x10000000)) {
                continue;
            }
            std::cout << "Checking plane type " << PlaneTypes[newType + 0x10000000].Name << std::endl;

            auto &qPlayer = Sim.Players.Players[0];

            std::vector<int> planeIds;
            for (const auto &type : bestPlaneTypes) {
                planeIds.push_back(qPlayer.BuyPlane(type, nullptr));
            }
            planeIds.push_back(qPlayer.BuyPlane(newType, nullptr));

            auto gain = _run(1, planeIds);
            if (gain > bestGain) {
                bestGain = gain;
                bestType = newType;
            }
        }

        if (-1 == bestType) {
            break;
        }
        std::cout << "Best next plane type is " << PlaneTypes[bestType + 0x10000000].Name << std::endl;
        bestPlaneTypes.push_back(bestType);
    }

    for (const auto &i : bestPlaneTypes) {
        std::cout << "Final plane list: " << PlaneTypes[i + 0x10000000].Name << std::endl;
    }
}

int64_t run(int numPasses) {
    Init(50);
    auto &qPlayer = Sim.Players.Players[0];
    std::vector<int> planeIds;
    for (int i = 0; i < 10; i++) {
        planeIds.push_back(qPlayer.BuyPlane(106, nullptr));
        planeIds.push_back(qPlayer.BuyPlane(111, nullptr));
        planeIds.push_back(qPlayer.BuyPlane(111, nullptr));
    }
    return _run(numPasses, planeIds);
}

int64_t _run(int numPasses, const std::vector<int> &planeIds) {
    auto &qPlayer = Sim.Players.Players[0];
    for (auto &plane : qPlayer.Planes) {
        plane.Flugplan.StartCity = plane.Ort = Sim.HomeAirportId;
        plane.Flugplan.UpdateNextFlight();
        plane.Flugplan.UpdateNextStart();
        plane.CheckFlugplaene(qPlayer.PlayerNum);
    }

    for (int i = 0; i < numPasses; i++) {
        auto source = BotPlaner::JobOwner::InternationalFreight;
        std::vector<int> cities;
        if (source == BotPlaner::JobOwner::TravelAgency) {
            ReisebueroAuftraege.FillForReisebuero();
        } else if (source == BotPlaner::JobOwner::International) {
            for (int cityNum = 0; cityNum < AuslandsAuftraege.size(); cityNum++) {
                if (Cities.IsInAlbum(cityNum)) {
                    GameMechanic::refillFlightJobs(cityNum);
                    cities.push_back(cityNum);
                }
            }
        } else if (source == BotPlaner::JobOwner::InternationalFreight) {
            for (int cityNum = 0; cityNum < AuslandsFrachten.size(); cityNum++) {
                if (Cities.IsInAlbum(cityNum)) {
                    GameMechanic::refillFlightJobs(cityNum);
                    cities.push_back(cityNum);
                }
            }
        }

        // std::cout << "====================" << std::endl;
        BotPlaner planer(qPlayer, qPlayer.Planes, source, cities);
        auto solutions = planer.planFlights(planeIds, 2);
        planer.applySolution(qPlayer, solutions);
        int nIncorrect = Helper::checkFlightJobs(qPlayer, true);
        if (nIncorrect > 0) {
            break;
        }
    }

    int64_t totalGain = 0;
    for (auto planeId : planeIds) {
        totalGain += Helper::calculateScheduleInfo(qPlayer, planeId).gain;
    }
    return totalGain;
}

int64_t benchmark(int numPasses) {
    std::cout << "kNumBestToAdd = " << kNumBestToAdd << std::endl;
    std::cout << "kNumToAdd = " << kNumToAdd << std::endl;
    std::cout << "kNumToRemove = " << kNumToRemove << std::endl;
    std::cout << "kTempStart = " << kTempStart << std::endl;
    std::cout << "kTempStep = " << kTempStep << std::endl;

    std::vector<int64_t> r;
    for (int i = 0; i < numAveraged; i++) {
        r.push_back(run(numPasses));
    }
    int64_t mean = std::accumulate(r.begin(), r.end(), 0) / numAveraged;
    int64_t stddev = std::accumulate(r.begin(), r.end(), 0LL, [mean](int64_t acc, int64_t val) { return acc + (val - mean) * (val - mean); });
    stddev = std::round(std::sqrt(stddev / numAveraged));

    std::cout << "averaged benchmark result: " << Insert1000erDots(mean).c_str() << " (stddev = " << Insert1000erDots(stddev).c_str() << ")" << std::endl;
    return mean;
}

int main(int argc, char *argv[]) {

    int numPasses = 1;
    if (argc > 1) {
        numPasses = atoi(argv[1]);
    }
    if (argc > 2) {
        kNumBestToAdd = atoi(argv[2]);
    }
    if (argc > 3) {
        kNumToAdd = atoi(argv[3]);
    }
    if (argc > 4) {
        kNumToRemove = atoi(argv[4]);
    }
    if (argc > 5) {
        kTempStart = atoi(argv[5]);
    }
    if (argc > 6) {
        kTempStep = atoi(argv[6]);
    }

    // findBestPlaneTypes();
    benchmark(numPasses);

    redprintf("END");

    return 0;
}

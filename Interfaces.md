| **identifier**   | **Description**                                                                                                    | **Content**                        | **From**                | **To**                 | **Protocol** | **Reference**                  | **Version** |
| ---------------- | ------------------------------------------------------------------------------------------------------------------ | ---------------------------------- | ----------------------- | ---------------------- | ------------ | ------------------------------ | ----------- |
| **CSC-XBIP-PR**  | Interface from Acquisition Stations to Production Systems providing payload                                        | CADU chunks                        | Data

Acquisition       | Systematic

Production | HTTPS        | ESA-EOPG-EOPGM-SP-1            | 1.1         |
| **CSC-EDIP-PR**  | Interface from EDRS Service to Production Systems providing payload                                                | CADU chunks                        | EDRS Service            | Systematic

Production | ftps         | FTPS GMES-GSEG-EOPG-IC-12-0025 | X.Y         |
| **CSC-PODIP-PR** | Interface from Precise Orbit Determination element to Production Systems                                           | POD Aux Files                      | POD                     | Systematic

Production | HTTPS        | ESA-EOPG-EOPGC-IF-3            | 1.4         |
| **CSC-AUX-PR**   | Interface from Auxiliary Data Gathering Service to Production Systems                                              | Aux Files from External Providers  | Auxiliary Data

Service | Systematic

Production | HTTPS        | ESA-EOPG-EOPGC-IF-3            | 1.4         |
| **CSC-PRIP-FOS** | Interface from Production Systems to FOS for HTKM                                                                  | data Housekeeping & Telemetry data | Systematic

Production  | FOS                    | HTTPS        | ESA-EOPG-EOPGC-IF-3            | 1.4         |
| **CSC-PRIP-POD** | Interface from Production Systems to

POD to make GNSS and annotations

available for precise orbit

determination | Sentinel GNSS data                 | Systematic

Production  | POD                    | HTTPS        | ESA-EOPG-EOPGC-IF-3            | 1.4         |
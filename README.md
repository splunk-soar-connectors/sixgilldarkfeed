# Sixgill Darkfeed

Publisher: Sixgill <br>
Connector Version: 2.1.0 <br>
Product Vendor: Sixgill <br>
Product Name: Darkfeed <br>
Minimum Product Version: 7.0.0

Sixgill's premium underground intelligence collection capabilities, real-time collection, and advanced warning about IOCs help you keep your edge against unknown threats

### Configuration variables

This table lists the configuration variables required to operate Sixgill Darkfeed. These variables are specified when configuring a Darkfeed asset in Splunk SOAR.

VARIABLE | REQUIRED | TYPE | DESCRIPTION
-------- | -------- | ---- | -----------
**sixgill_client_id** | required | string | Sixgill Client ID |
**sixgill_client_secret_key** | required | password | Sixgill Client Secret Key |
**phantom_auth_token** | required | password | Phantom authorization token |
**verify_ssl** | optional | boolean | Verify SSL Certificate |

### Supported Actions

[test connectivity](#action-test-connectivity) - Validate the asset configuration for connectivity using supplied configuration <br>
[on poll](#action-on-poll) - Scheduled/Automated ingestion of all the new Darkfeed IOCs detected since the last ingestion <br>
[enrich ip](#action-enrich-ip) - Query the Sixgill Darkfeed for the specified IP and receive all the IOCs matching that IP <br>
[enrich url](#action-enrich-url) - Query the Sixgill Darkfeed for the specified URL and receive all the IOCs matching that URL <br>
[enrich domain](#action-enrich-domain) - Query the Sixgill Darkfeed for the specified domain and receive all the IOCs matching that domain <br>
[enrich hash](#action-enrich-hash) - Query the Sixgill Darkfeed for the specified hash and receive all the IOCs matching that hash <br>
[enrich post id](#action-enrich-post-id) - Query the Sixgill Darkfeed for the specified Sixgill Post ID (i.e. unique identifier of a specific post shared in the underground) and receive all the IOCs shared in that post <br>
[enrich threat actor](#action-enrich-threat-actor) - Query the Sixgill Darkfeed for the specified threat actor and receive all the IOCs shared by that threat actor

## action: 'test connectivity'

Validate the asset configuration for connectivity using supplied configuration

Type: **test** <br>
Read only: **True**

#### Action Parameters

No parameters are required for this action

#### Action Output

No Output

## action: 'on poll'

Scheduled/Automated ingestion of all the new Darkfeed IOCs detected since the last ingestion

Type: **ingest** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**container_id** | optional | Container IDs to limit the ingestion to | numeric | |
**start_time** | optional | Start of time range, in epoch time (milliseconds) | string | |
**end_time** | optional | End of time range, in epoch time (milliseconds) | string | |
**container_count** | optional | Maximum number of container records to query for | numeric | |
**artifact_count** | optional | Maximum number of artifact records to query for | numeric | |

#### Action Output

No Output

## action: 'enrich ip'

Query the Sixgill Darkfeed for the specified IP and receive all the IOCs matching that IP

Type: **investigate** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**ip** | required | Enrich IP Address indicator with Sixgill Darkfeed | string | `ip` |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.ip | string | `ip` | |
action_result.data.\*.indicator_value | string | `ip` | 1.1.1.1 |
action_result.data.\*.valid_from | string | | 2015-01-01T15:38:42.969Z |
action_result.data.\*.sixgill_severity | string | | 90 |
action_result.data.\*.sixgill_confidence | string | | 90 |
action_result.data.\*.sixgill_feedname | string | | dark_web_hashes |
action_result.data.\*.description | string | | Hash attributed to malware that was discovered in the dark and deep web |
action_result.data.\*.sixgill_posttitle | string | | |
action_result.data.\*.sixgill_source | string | | forum_pediy |
action_result.data.\*.sixgill_actor | string | | Samurai Panda |
action_result.data.\*.Mitre_Pattern | string | | |
action_result.data.\*.Virus_Total | string | | |
action_result.data.\*.labels | string | | malicious-activity malware build-capabilities |
action_result.data.\*.sixgill_postid | string | | 8086096cac4da7bb2df28ea09bb46d129662edda |
action_result.status | string | | success failed |
action_result.message | string | | |
action_result.summary | string | | |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'enrich url'

Query the Sixgill Darkfeed for the specified URL and receive all the IOCs matching that URL

Type: **investigate** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**url** | required | Enrich URL indicator with Sixgill Darkfeed | string | `url` |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.url | string | `url` | |
action_result.data.\*.indicator_value | string | `url` | https://testurl.com |
action_result.data.\*.valid_from | string | | 2015-01-01T15:38:42.969Z |
action_result.data.\*.sixgill_severity | string | | 90 |
action_result.data.\*.sixgill_confidence | string | | 90 |
action_result.data.\*.sixgill_feedname | string | | dark_web_hashes |
action_result.data.\*.description | string | | Hash attributed to malware that was discovered in the dark and deep web |
action_result.data.\*.sixgill_posttitle | string | | |
action_result.data.\*.sixgill_source | string | | forum_pediy |
action_result.data.\*.sixgill_actor | string | | Samurai Panda |
action_result.data.\*.Mitre_Pattern | string | | |
action_result.data.\*.Virus_Total | string | | |
action_result.data.\*.labels | string | | malicious-activity malware build-capabilities |
action_result.data.\*.sixgill_postid | string | | 8086096cac4da7bb2df28ea09bb46d129662edda |
action_result.status | string | | success failed |
action_result.message | string | | |
action_result.summary | string | | |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'enrich domain'

Query the Sixgill Darkfeed for the specified domain and receive all the IOCs matching that domain

Type: **investigate** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**domain** | required | Enrich Domain indicator with Sixgill Darkfeed | string | `domain` |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.domain | string | `domain` | |
action_result.data.\*.indicator_value | string | `domain` | testurl.com |
action_result.data.\*.valid_from | string | | 2015-01-01T15:38:42.969Z |
action_result.data.\*.sixgill_severity | string | | 90 |
action_result.data.\*.sixgill_confidence | string | | 90 |
action_result.data.\*.sixgill_feedname | string | | dark_web_hashes |
action_result.data.\*.description | string | | Hash attributed to malware that was discovered in the dark and deep web |
action_result.data.\*.sixgill_posttitle | string | | |
action_result.data.\*.sixgill_source | string | | forum_pediy |
action_result.data.\*.sixgill_actor | string | | Samurai Panda |
action_result.data.\*.Mitre_Pattern | string | | |
action_result.data.\*.Virus_Total | string | | |
action_result.data.\*.labels | string | | malicious-activity malware build-capabilities |
action_result.data.\*.sixgill_postid | string | | 8086096cac4da7bb2df28ea09bb46d129662edda |
action_result.status | string | | success failed |
action_result.message | string | | |
action_result.summary | string | | |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'enrich hash'

Query the Sixgill Darkfeed for the specified hash and receive all the IOCs matching that hash

Type: **investigate** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**hash** | required | Enrich Hash indicator with Sixgill Darkfeed | string | `hash` |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.hash | string | `hash` | |
action_result.data.\*.indicator_value | string | `hash` | 61adfe7zhg456178314d8f86532b3cd1c60bda |
action_result.data.\*.valid_from | string | | 2015-01-01T15:38:42.969Z |
action_result.data.\*.sixgill_severity | string | | 90 |
action_result.data.\*.sixgill_confidence | string | | 90 |
action_result.data.\*.sixgill_feedname | string | | dark_web_hashes |
action_result.data.\*.description | string | | Hash attributed to malware that was discovered in the dark and deep web |
action_result.data.\*.sixgill_posttitle | string | | |
action_result.data.\*.sixgill_source | string | | forum_pediy |
action_result.data.\*.sixgill_actor | string | | Samurai Panda |
action_result.data.\*.Mitre_Pattern | string | | |
action_result.data.\*.Virus_Total | string | | |
action_result.data.\*.labels | string | | malicious-activity malware build-capabilities |
action_result.data.\*.sixgill_postid | string | | 8086096cac4da7bb2df28ea09bb46d129662edda |
action_result.status | string | | success failed |
action_result.message | string | | |
action_result.summary | string | | |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'enrich post id'

Query the Sixgill Darkfeed for the specified Sixgill Post ID (i.e. unique identifier of a specific post shared in the underground) and receive all the IOCs shared in that post

Type: **investigate** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**postid** | required | Enrich Post ID with Sixgill Darkfeed | string | |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.postid | string | | |
action_result.data.\*.indicator_type | string | | |
action_result.data.\*.indicator_value | string | | |
action_result.data.\*.valid_from | string | | 2015-01-01T15:38:42.969Z |
action_result.data.\*.sixgill_severity | string | | 90 |
action_result.data.\*.sixgill_confidence | string | | 90 |
action_result.data.\*.sixgill_feedname | string | | dark_web_hashes |
action_result.data.\*.description | string | | Hash attributed to malware that was discovered in the dark and deep web |
action_result.data.\*.sixgill_posttitle | string | | |
action_result.data.\*.sixgill_source | string | | forum_pediy |
action_result.data.\*.sixgill_actor | string | | Samurai Panda |
action_result.data.\*.Mitre_Pattern | string | | |
action_result.data.\*.Virus_Total | string | | |
action_result.data.\*.labels | string | | malicious-activity malware build-capabilities |
action_result.data.\*.sixgill_postid | string | | 8086096cac4da7bb2df28ea09bb46d129662edda |
action_result.status | string | | success failed |
action_result.message | string | | |
action_result.summary | string | | |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

## action: 'enrich threat actor'

Query the Sixgill Darkfeed for the specified threat actor and receive all the IOCs shared by that threat actor

Type: **investigate** <br>
Read only: **True**

#### Action Parameters

PARAMETER | REQUIRED | DESCRIPTION | TYPE | CONTAINS
--------- | -------- | ----------- | ---- | --------
**actor** | required | Enrich Actor indicator with Sixgill Darkfeed | string | |

#### Action Output

DATA PATH | TYPE | CONTAINS | EXAMPLE VALUES
--------- | ---- | -------- | --------------
action_result.parameter.actor | string | | |
action_result.data.\*.indicator_type | string | | |
action_result.data.\*.indicator_value | string | | |
action_result.data.\*.valid_from | string | | 2015-01-01T15:38:42.969Z |
action_result.data.\*.sixgill_severity | string | | 90 |
action_result.data.\*.sixgill_confidence | string | | 90 |
action_result.data.\*.sixgill_feedname | string | | dark_web_hashes |
action_result.data.\*.description | string | | Hash attributed to malware that was discovered in the dark and deep web |
action_result.data.\*.sixgill_posttitle | string | | |
action_result.data.\*.sixgill_source | string | | forum_pediy |
action_result.data.\*.sixgill_actor | string | | Samurai Panda |
action_result.data.\*.Mitre_Pattern | string | | |
action_result.data.\*.Virus_Total | string | | |
action_result.data.\*.labels | string | | malicious-activity malware build-capabilities |
action_result.data.\*.sixgill_postid | string | | 8086096cac4da7bb2df28ea09bb46d129662edda |
action_result.status | string | | success failed |
action_result.message | string | | |
action_result.summary | string | | |
summary.total_objects | numeric | | 1 |
summary.total_objects_successful | numeric | | 1 |

______________________________________________________________________

Auto-generated Splunk SOAR Connector documentation.

Copyright 2026 Splunk Inc.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and limitations under the License.

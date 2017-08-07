# Introduction

The Open Hub displays license information in the Project Show page, such as https://www.openhub.net/p/firefox.  The Licenses section of the "Quick Reference" states that the following licenses are in effect: GPL-2.0+, LGPL, and MPL-1.1. 

One can click on the "Licenses" link and get to: https://www.openhub.net/p/firefox/licenses, which lists the licences, provides the ability to remove them and add new ones. But really provides no information about the licenses. 

Similarly, one can click on one of the licenses, say "GPL-2.0+" and get to https://www.openhub.net/licenses/gpl, which contains the text of license. While that is certainly definitive, it isn't easily understood.

Each license generally contains a set of requirements that are allowed, prohibited, required, or undefined. These include
* Commercial Use -- Describes how the software be used commercially
* Modifiable -- Describes how the software be modified and derivatives created
* Distributable -- Describes if the software be distributed and the impact of modification
* Place Warranty -- Describes the ability to place a warranty on the software
* Sublicensable -- Describes if the license permits sub-licensing
* Liability -- Describes the warranty and if the software or license owner can be held liable for damages
* Distribute Original -- Describes whether the original software, or instructions to the original, must be distributed
* Disclose Source -- Describes whether the source code must be made available
* Include Copyright -- Describes whether the original copyright must be included
* State Changes -- Describes whether significant changes to the original source must be disclosed
* Include License -- Describes whether the full text of the license must be included in the modified software
* Private Use -- Describes whether the software may be used for private use
* Use Trademarks -- Describes the allowance of using contributor names, trademarks or logos
* Include Notice -- Describes whether a notice must be included in documentation and what that notice must contain
* Use Patent Claims -- Describes the rights to use patent claims of contributors to the code
* Include Install Instructions -- If the software is part of a consumer device, you must include installation information to modify and reinstall the software.
* Give Credit -- Include a notice in each source file
* Compensate Damages -- If part of commercial product, you must defend and compensate the contributor from lawsuits & damages caused by your commercial offering
* Rename -- Describes the ability or requirement to change the software's name if modified or distributed

These are the top 50 most popular licenses of the 505 currently available licenses on active projects on the Open Hub:

    id  |                            name                             |     abbreviation     | count
      3 | GNU General Public License v2.0 or later                    | GPL-2.0+             | 64320
     16 | Apache License 2.0                                          | Apache-2.0           | 63082
    161 | GNU General Public License v3.0 or later                    | GPL-3.0+             | 60590
     13 | MIT License                                                 | MIT                  | 34824
      1 | GNU Library or "Lesser" GPL (LGPL)                          | LGPL                 | 21535
      7 | BSD 4-clause (University of California-Specific)            | BSD-4-Clause-UC      | 20123
    206 | Artistic License/GPL                                        | artistic_gpl         | 10629
    150 | Microsoft Public License                                    | MS-PL                |  8507
    357 | Microsoft Public License                                    | Ms-PL                |  8343
     29 | Mozilla Public License 1.1                                  | MPL-1.1              |  6888
     19 | Eclipse Public License 1.0                                  | EPL-1.0              |  6081
    429 | BSD 3-clause "New" or "Revised" License                     | BSD-3-Clause         |  5451
    122 | GNU General Public License v3.0 only                        | GPL-3.0              |  3426
    234 | GNU Lesser General Public License v2.1 or later             | LGPL-2.1+            |  2443
    151 | Microsoft Reciprocal License                                | MS-RL                |  1586
    185 | GNU Lesser General Public License v3.0 only                 | LGPL-3.0             |  1462
    474 | GPL 2                                                       | GPL2                 |  1063
     12 | Common Development and Distribution License 1.0             | CDDL-1.0             |   839
    117 | Artistic License 2.0                                        | Artistic-2.0         |   752
    479 | GNU General Public License v3.0                             | GPLv3                |   629
    485 | GNU General Public License 3 or later                       | GPLv3+               |   600
    126 | BSD 2-clause "Simplified" License                           | BSD-2-Clause         |   589
     60 | Ruby License                                                | Ruby                 |   513
    222 | GNU Affero General Public License 3.0 or later              | AGPL 3.0+            |   498
    358 | GNU Lesser General Public License v3.0 or later             | LGPL-3.0+            |   447
    306 | GNU Lesser General Public License v2.1 only                 | LGPL-2.1             |   431
     81 | Public Domain / GPL When Compiled                           | PD/GWC               |   419
    135 | GNU Affero General Public License v3.0                      | AGPL-3.0             |   379
    301 | GNU GENERAL PUBLIC LICENSE                                  | GPLv3                |   331
    453 | GNU General Public License v2.0 only                        | GPL-2.0              |   319
      4 | Apache License 1.1                                          |                      |   318
    340 | BSD 2-clause "FreeBSD" License                              | BSD-2-Clause-FreeBSD |   288
    348 | Mozilla Public License 2.0                                  | MPL-2.0              |   250
     21 | zlib License (aka zlib/libpng)                              | Zlib                 |   229
    261 | Creative Commons Attribution Share Alike 3.0                | CC-BY-SA-3.0         |   223
    528 | GNU General Public License version 2                        | GNU GPL v2           |   191
    578 | GPL 3                                                       | GPL 3                |   181
    290 | ISC License                                                 | ISC                  |   166
     20 | Common Public License 1.0                                   | CPL-1.0              |   156
     17 | Academic Free License v3.0                                  | AFL-3.0              |   156
    523 | GNU Public License version 3                                | GPL 3                |   145
    461 | Public Domain                                               | Shareware            |   145
    274 | WTFPL                                                       | WTFPL                |   143
    128 | GNU General Public License 1.0                              | GPL1                 |   135
      6 | PHP License v3.0                                            | PHP-3.0              |   124
     65 | Creative Commons Attribution Non Commercial Share Alike 2.5 | CC-BY-NC-SA-2.5      |   123
    174 | GPL + Classpath Exception                                   | GPL+link             |   121
    133 | GNU Free Documentation License v1.2                         | GFDL-1.2             |   118
    482 | LGPLv3 + static link exception (ZeroMQ)                     | LGPLv3++             |   110
     10 | Artistic License                                            |                      |   102

# Feature
The Enhanced License Display Feature will add a new section to the Project Show page for license information. Each license will be displayed, one at a time, in the section. When there is more than one license, the licenses will auto-scroll on a timer. The section will provide left and right arrows to allow the user to change the displayed license. When there is no declared license, the section will not display.

For each license, the section will illustrate which license attributes are permissible, prohibited and required. Undefined license attributes will not be displayed.

## Process
To display this license information, each of the top 50 licenses will need to have the attributes defined as permissible, prohibited, required or undefined. 

There will need to be mechanism for displaying a message for licenses that have not been described.

There will need to be a mechanism for displaying that there are no attributes defined for a particular category.

## Design
Each of the options described above may be "permitted", "forbidden", "required" or "undefined". Each licence will have a set of these options, and there may be others found during this process.

One design option is to extend the licenses table, which currently is defined as:

        Column    |  Type   |                       Modifiers
     id           | integer | not null default nextval('licenses_id_seq'::regclass)
     vanity_url   | text    |
     name         | text    |
     abbreviation | text    |
     url          | text    |
     description  | text    |
     deleted      | boolean | default false
     locked       | boolean | default false

### One Column per License Permission

Given the current list of options, this would add 19 columns to the table. Since each of these options are attributes of the license, it is reasonable to consider extending the licenses table. An undesirable aspect of this design is that when a new attribute needs to be added to the system, it will require a database schema update.

Another design option is to create a new table of license_permissions which would include a unique FK reference to the licenses table, and the 19 columns.  This creates a clean partition between the license and the set of options, but increases query complexity because the two tables must always be joined in order to extract the set of options.

### Three Columns: License Permission by Permissibility

An alternative approach is to add only three columns to either the licenses tale or create the new license_permissions table with only the unique FK reference and three columns. The columns would be "permitted", "forbidden", "required" and there would be an array of options in each column.  This would allow new options to be created and defined in the future without requiring schema migrations.

### Representing a License Permission

Another facet is the representation of the license permissions. Each could be a class, e.g. `CommercialUse`, that derives from a base `LicensePermission` model. This would provide an extensible model set of a single base and (currently) 19 derived classes. At this point, it is appropriate to ask whether the object model might have additional derivations.  While the `CommercialUse` model may not have opportunities for subclassing, the entire Creative Commons license set may offer opportunities to subclass -- `Attribution` may have subclasses `AttributionShareAlike` and `AttributionNoDerivatives`. But the challenge with this, as with so many matrix type relationships, is to derive a justifiable and consistent object hierarchy. Which should be the parent class to "Attribution Non-Commercial Share Alike": "Attribution Non-Commercial" or "Attribution Share Alike"?

To avoid this scenario in which there are no clear and consistent answers, it may be best to consider a single `LicensePermission` model with the attributes necessary to display it, such as its display name, hover text, and icon. Each type of permission would be an instance of the `LicensePermission` model. This makes is much easier to add and modify new license permissions -- it would be a database operation instead of a code update.

To record the permission set for a license, we can now return to the three column model -- `permitted`, `forbidden`, `required`.  If these were to be added to the existing licenses table, then the name would need to have more detail; such as `permitted_license_permissions`, etc.  Since that is likely to be unwieldy, creating a new `licenses_license_permissions table makes sense, and now, since there is a join table, the three column model can be dropped for a simple state field.

While this creates the requirement that the licenses permissions list must always be accessed through join tables, this is a very light-weight join and the complexity can be masked through the use of scopes.

### Design Recommendation:
* Add a new model `LicensePermission` and table `license_permissions` with the attributes
** Name
** Description (used for display or hover text)
** Icon
* Add a new join table `licenses_license_permissions` with a FK to the `licenses` table and a FK to the `license_permissions` table and a state `permission_type`, which will be an enumeration of "permitted", "forbidden", or "required"
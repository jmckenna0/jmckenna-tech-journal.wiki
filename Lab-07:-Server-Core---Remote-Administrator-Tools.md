# Mapping S:\ to \\FS01-JACKSON\Sales via Group Policy

## Steps
* Opened Group Policy Management 
* Went into jackson.local domain
* Created new group policy linked to the domain, "Map S Drive - Sales"
* Edited GPO > User Configuration Preferences > Windows Settings > Drive Maps > New > Mapped Drive
* Common tab: Checked "Run in logged-on user's security context" and "Item-level targeting" (navigated to Item-level targeting > Security Group > Sales-Users)

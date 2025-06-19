Mary Alba is a 26 year old Secretary to a Junior Partner at a major Law firm
in New York City. She has a B.A. in Business Administration from Yale
University. In addition to her many job duties, she is tasked with scheduling
multiple meetings a week with high profile clients and other colleagues at the
law firm.

Mary is proficient in spreadsheet software, such as Excel and Google Sheets, and
has basic IT skills. She took an introductory CS course as an elective back at
Yale. She believes her current process of manually checking availability for
"must-have" and "optional" attendees wastes a lot of time and causes unneeded
stress that makes doing her job difficult. On most days she spends up to 12+
hours a day at work and even some weekends. She wants to

## Scenarios

### Scenario 1: Case Strategy Meeting by Ragib Asif

Mary is tasked with scheduling a meeting to discuss strategy for a high profile
case with a major corporation. The meeting **must** have the following attendees: the Junior Partner, a
Senior partner, the CEO of the client company, the client's head of legal counsel,
and the CFO of the client company. There are also some option attendees who
might attend but do not have as much priority to the case as the aforementioned
attendees. These lower weight attendees include: paralegals, junior lawyers,
office assistants, client company associates and junior legal counsel
members, and client company office assistants. These lower weight potential
attendees also have varying weights. For example, client company office assistants
have much lower weight than junior lawyers.

Mary sends out a Google Form invite to all the potential attendees that asks
them for their scheduling availability based on predetermined date and time
options. All the recipients respond with their preferences and the data gets
stored in a csv. Mary notices that there are no dates where all attendees are
available and there are dates where some must have attendees are not available.
She has no choice but to manually go through the list of attendees and cross
check availability.

Mary loads up the CSV into SORTER to see which dates have all the must-have
attendees
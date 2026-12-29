# Kyaku

A self-hostable support application where users named operators handle customer requests (tickets).

## Language

**Operator**:
A user of Kyaku who handles customers' requests. An operator is always a person on the support team, never a program.
_Avoid_ (in prose and the UI): agent, staff, support rep. Code isn't linted for `agent`, since it is also the word for software agents, such as AI agents.

**Customer**:
The person who makes a request and so starts a ticket. A customer isn't an operator and doesn't use Kyaku's operator interface.
_Avoid_ (in prose and the UI): user (ambiguous, since operators are users too), client, requester.

**Ticket**:
A customer's request, handled by one or more operators from the moment it is made until it is resolved.
_Avoid_ (in prose and the UI): case, issue, conversation. Code isn't linted for these, since `issue` and `case` are also everyday code words.

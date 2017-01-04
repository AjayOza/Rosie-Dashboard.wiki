##Controllers, components and design/layout 
###Using fake data

Various tests showed that Angular JS 1.5, component based testing was difficult.
The initial intent was to have a master component (controller) that has all the data, then have nested components with their own children, thus:

    Master
      L1 > T1, T2
      L2 > T3
      L3 > T4

Tested here:
[Plunk 1](https://plnkr.co/edit/3jxytjbNpg4Z7gSaof23?p=catalogue)
[Plunk 2](https://plnkr.co/edit/lfyKrA3VOD9jNYuck0SD?p=preview)

Kanban (projects: \*\*ngComm) will have to be stopped. Now try \*\*ngComm2



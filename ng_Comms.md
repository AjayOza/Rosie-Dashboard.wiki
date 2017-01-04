##Controllers, components and design/layout 
###Using fake data

Various tests showed that Angular JS 1.5, component based testing was difficult.
The initial intent was to have a master component (controller) that has all the data, then have nested components with their own children, thus:

    Master
      L1 > T1, T2
      L2 > T3
      L3 > T4

Tested here:
[Plunek 1](https://plnkr.co/edit/3jxytjbNpg4Z7gSaof23?p=catalogue)
[Plunek 2](https://plnkr.co/edit/lfyKrA3VOD9jNYuck0SD?p=preview)

Difficulties were that the two-way binding required complex coding with event monitoring and possible need for watches. Downside is that code becomes less re-usable. Using an injection method (not fully tested) would have required too many files which would be difficult to manage.

Kanban (projects: \*\*ngComm) will have to be stopped. Now try \*\*ngComm2

The new model is to have all of the data accessed manipulated in a single controller of a component which has all of the html in a single template (separate file).



# RAP Support

Since version 2.6.0 it is possible to use NatTable with RAP. For this several modifications needed to be done in the NatTable Core, to avoid issues when running with RAP. A detailed description about those modifications can be found in the [corresponding pull request](https://github.com/eclipse-nattable/nattable/pull/146).

To support NatTable in RAP the [NatTable RAP fragment](https://github.com/eclipse-nattable/nattable-rap/tree/master/org.eclipse.nebula.widgets.nattable.rap) needs to be added to the runtime. The fragment uses [Byte Buddy](https://github.com/raphw/byte-buddy) to inject the necessary RAP features to NatTable. This is necessary because `NatTable` is based on `Canvas`, but we need a specialized `CanvasOperationHandler` to get everything working in NatTable. This is especially necessary for the mouse interactions and the scrolling. A detailed description on the details of the fragment can be found in the [NatTable RAP GitHub Repository](https://github.com/eclipse-nattable/nattable-rap).

![NatTable Examples RAP](images/nattable_examples_rap.png "NatTable Examples RAP")
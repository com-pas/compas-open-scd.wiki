We intend to migrate from MWC (Material Web Components) to oscd-ui components (https://github.com/OMICRONEnergyOSS/oscd-ui). Here is a list of changes in the API that might be useful for migratings plugins.

## mwc-icon-button
```
<mwc-icon-button icon="edit">
</mwc-icon-button>
```
->
```
<oscd-icon-button>
  <oscd-icon>edit</oscd-icon>
</oscd-icon-button>
```

## mwc-list-item
```
<mwc-list-item>
  <span slot="meta">Stuff at the end</span> 
</mwc-list-item>
```
->
```
<oscd-list-item>
  <span slot="end">Stuff at the end</span>
</oscd-list-item>
```
The `style` object of a feature should as the follwing schema: 
```typescript
{
  opacity: number,
  initial: VisualizeStyle,
  hover: Partial<VisualizeStyle>
}
```

[see about VisualizeStyle](/AnSyn/ansyn/blob/master/src/app/@ansyn/imagery/model/visualizers/visualizer-style.ts)
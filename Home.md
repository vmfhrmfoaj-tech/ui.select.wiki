## react 변경감지 및 observe, OwnProps, StoreProps의 이해

### OwnProps, StoreProps
``` javascript
// parent로부터 전달받을 props정의
interface OwnProps {}

// store의 데이터를 참조할 데이터들.
interface StoreProps {
  renderState: RenderState;
  options: OptionsType;
  isOpen: boolean;
  selected: string;
}

type Props = OwnProps & StoreProps & DispatchProps;

export class WrappedComponentextends Component<Props> {
}

export const ExportComponent = connect<StoreProps, OwnProps>((store, own) => {

  // return 되는 객체는 컴포넌트 생성시 connect후 컴포넌트 생성시 observe 처리됨.
  // reference값의 경우 대상이 되지 않으므로 직접참조로 값을 가져야 props의 변경 전파를 감지 할 수 있음.
  // eg) isOpen값의경우 store.renderState.isOpen 처림 값으로 직접 참조하여야 함.
  return {
    renderState: store.renderState,
    options: store.options,
    isOpen: store.renderState.isOpen,
    selected: store.selected,
  };
})(WrappedComponent);
```

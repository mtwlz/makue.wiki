## Description
You push them, and they do things.

## Preview
(tba)

## Usage
```jsx
import { Button, Card } from '/makue'

const Demo = () => {
    // Button test functions
    const [buttonState, setButtonState] = useState('None');
    const buttonClick = (context) => setButtonState(context);

    return (
        <Card>
          <h2>Buttons</h2>
          <p>Button clicked: {buttonState}</p>
          <div style={{ display: 'flex', gap: '5px', flexWrap: 'wrap' }}>
            <Button context="primary" onClick={() => buttonClick('Primary')}>
              Primary
            </Button>
            <Button context="secondary" onClick={() => buttonClick('Secondary')}>
              Secondary
            </Button>
            <Button context="success" onClick={() => buttonClick('Success')}>
              Success
            </Button>
            <Button context="danger" onClick={() => buttonClick('Danger')}>
              Danger
            </Button>
            <Button context="caution" onClick={() => buttonClick('Caution')}>
              Caution
            </Button>
            <Button context="info" onClick={() => buttonClick('Info')}>
              Info
            </Button>
            <Button context="important" onClick={() => buttonClick('Important')}>
              Important
            </Button>
          </div>
        </Card>
    )
};
```

## Props
| Name | Required | Type | Description |
|------|----------|------|-------------|
| children | **Yes** | JSX Elements or Plain Text | You'll probably want to include the button's label as a child. |
| onClick | **Yes** | Function | Something that happens when the user clicks the button. |
| context | No | String | Color scheme, default is gray. Use primary, secondary, success, danger, caution, info, important. |
| bordered | No | Boolean | Triggers alternate style. |
| disabled | No | Boolean | Prevents the user from clicking the button. |
----------------------------------------
# UI Development Guide

This guide covers building user interfaces for Decky plugins using React and the `@decky/ui` component library.

## Table of Contents

1. [UI Architecture](#ui-architecture)
2. [Decky UI Components](#decky-ui-components)
3. [Layout Components](#layout-components)
4. [Input Components](#input-components)
5. [Navigation](#navigation)
6. [Modals and Dialogs](#modals-and-dialogs)
7. [Icons and Assets](#icons-and-assets)
8. [Styling and Theming](#styling-and-theming)
9. [Advanced Patterns](#advanced-patterns)

## UI Architecture

### How Plugin UI Renders

Decky plugins render inside Steam's Quick Access menu using **React Portals**:

```
┌─────────────────────────────────────┐
│   Steam Client (Quick Access)       │
│  ┌───────────────────────────────┐  │
│  │  Quick Access Menu            │  │
│  │  ┌─────────────────────────┐  │  │
│  │  │ Steam Settings          │  │  │
│  │  ├─────────────────────────┤  │  │
│  │  │ Decky Tab               │  │  │
│  │  │  ┌───────────────────┐  │  │  │
│  │  │  │ Plugin 1          │  │  │  │ ← Your plugin renders here
│  │  │  ├───────────────────┤  │  │  │
│  │  │  │ Plugin 2          │  │  │  │
│  │  │  └───────────────────┘  │  │  │
│  │  └─────────────────────────┘  │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

### Component Entry Point

Your plugin's default export is rendered as a tab in the Quick Access menu:

```tsx
import { VFC } from 'react';
import { PanelSection } from '@decky/ui';

const MyPlugin: VFC = () => {
  return (
    <PanelSection title="My Plugin">
      {/* Your UI here */}
    </PanelSection>
  );
};

export default MyPlugin;
```

## Decky UI Components

The `@decky/ui` package provides Steam-styled components that match the Steam Deck interface.

### Importing Components

```tsx
import {
  // Layout
  PanelSection,
  PanelSectionRow,
  Focusable,

  // Inputs
  ButtonItem,
  ToggleField,
  SliderField,
  TextField,
  DropdownItem,

  // Display
  Field,
  FieldLabel,

  // Navigation
  Navigation,
  Router,

  // Modals
  showModal,
  ModalRoot,

  // Utilities
  quickAccessMenuClasses,
  findSP,
} from '@decky/ui';
```

## Layout Components

### PanelSection

Container for grouping related UI elements:

```tsx
import { PanelSection, PanelSectionRow } from '@decky/ui';

<PanelSection title="Settings">
  <PanelSectionRow>
    Content goes here
  </PanelSectionRow>
  <PanelSectionRow>
    More content
  </PanelSectionRow>
</PanelSection>
```

**Props:**
- `title?: string` - Section header text
- `spinner?: boolean` - Show loading spinner
- `children` - Section content

**Example with spinner:**
```tsx
const [loading, setLoading] = useState(true);

<PanelSection title="Loading Data" spinner={loading}>
  {!loading && <PanelSectionRow>Data loaded!</PanelSectionRow>}
</PanelSection>
```

### PanelSectionRow

Individual row within a section:

```tsx
<PanelSectionRow>
  <ButtonItem onClick={() => alert('Hi')}>
    Click Me
  </ButtonItem>
</PanelSectionRow>
```

**Usage:**
- Use for each distinct UI element
- Automatically handles spacing and layout
- Can contain any content (text, inputs, custom components)

### Focusable

Container for custom keyboard/gamepad navigation:

```tsx
import { Focusable } from '@decky/ui';

<Focusable
  style={{ display: 'flex', gap: '1rem' }}
  onActivate={() => console.log('Activated')}
  onCancel={() => console.log('Cancelled')}
>
  <div>Focusable content</div>
</Focusable>
```

**Props:**
- `onActivate?: () => void` - Called when A button / Enter pressed
- `onCancel?: () => void` - Called when B button / Escape pressed
- `onGamepadDirection?: (direction) => void` - Handle D-pad input
- `style?: CSSProperties` - Custom styles
- `children` - Content

**Use cases:**
- Custom interactive elements
- Grid layouts with gamepad navigation
- Complex UI patterns

## Input Components

### ButtonItem

Primary button component:

```tsx
import { ButtonItem } from '@decky/ui';

<ButtonItem
  layout="below"
  onClick={() => console.log('Clicked')}
  disabled={false}
>
  Click Me
</ButtonItem>
```

**Props:**
- `layout?: "below" | "inline"` - Button layout style
- `onClick: () => void` - Click handler
- `disabled?: boolean` - Disable button
- `children` - Button text/content

**Layout modes:**
```tsx
// "below" - Full width, text below button
<ButtonItem layout="below" onClick={handleClick}>
  Save Settings
</ButtonItem>

// "inline" - Compact, text inline
<ButtonItem layout="inline" onClick={handleClick}>
  Apply
</ButtonItem>
```

### ToggleField

Boolean on/off toggle:

```tsx
import { ToggleField } from '@decky/ui';

const [enabled, setEnabled] = useState(false);

<ToggleField
  label="Enable Feature"
  description="Turns the feature on or off"
  checked={enabled}
  onChange={(newValue) => setEnabled(newValue)}
  disabled={false}
/>
```

**Props:**
- `label: string` - Toggle label
- `description?: string` - Helper text below label
- `checked: boolean` - Current state
- `onChange: (value: boolean) => void` - Change handler
- `disabled?: boolean` - Disable toggle

**With persistent settings:**
```tsx
import { useSetting } from '@decky/api';

const [enabled, setEnabled] = useSetting<boolean>('feature_enabled', false);

<ToggleField
  label="Auto-start"
  checked={enabled}
  onChange={setEnabled}
/>
```

### SliderField

Numeric slider input:

```tsx
import { SliderField } from '@decky/ui';

const [volume, setVolume] = useState(50);

<SliderField
  label="Volume"
  value={volume}
  min={0}
  max={100}
  step={1}
  onChange={(value) => setVolume(value)}
  showValue={true}
  disabled={false}
/>
```

**Props:**
- `label: string` - Slider label
- `value: number` - Current value
- `min: number` - Minimum value
- `max: number` - Maximum value
- `step?: number` - Increment step (default: 1)
- `onChange: (value: number) => void` - Change handler
- `showValue?: boolean` - Display current value
- `disabled?: boolean` - Disable slider
- `validValues?: number[]` - Limit to specific values
- `notchCount?: number` - Number of notches to display
- `notchLabels?: string[]` - Labels for notches

**Custom notches:**
```tsx
<SliderField
  label="Quality"
  value={quality}
  min={0}
  max={2}
  step={1}
  notchCount={3}
  notchLabels={['Low', 'Medium', 'High']}
  onChange={setQuality}
/>
```

### TextField

Text input field:

```tsx
import { TextField } from '@decky/ui';

const [name, setName] = useState('');

<TextField
  label="Name"
  value={name}
  onChange={(e) => setName(e.target.value)}
  placeholder="Enter your name"
  disabled={false}
/>
```

**Props:**
- `label?: string` - Field label
- `value: string` - Current value
- `onChange: (e) => void` - Change handler
- `placeholder?: string` - Placeholder text
- `disabled?: boolean` - Disable input
- `mustBeNumeric?: boolean` - Only allow numbers

**Numeric input:**
```tsx
const [port, setPort] = useState(8080);

<TextField
  label="Port"
  value={String(port)}
  onChange={(e) => setPort(Number(e.target.value))}
  mustBeNumeric={true}
/>
```

### DropdownItem

Dropdown selection:

```tsx
import { DropdownItem, DropdownOption } from '@decky/ui';

const options: DropdownOption[] = [
  { label: 'Option 1', data: 1 },
  { label: 'Option 2', data: 2 },
  { label: 'Option 3', data: 3 },
];

const [selected, setSelected] = useState(1);

<DropdownItem
  label="Select Option"
  menuLabel="Choose"
  rgOptions={options}
  selectedOption={selected}
  onChange={(option) => setSelected(option.data)}
  disabled={false}
/>
```

**Props:**
- `label: string` - Dropdown label
- `menuLabel: string` - Label shown in opened menu
- `rgOptions: DropdownOption[]` - Array of options
- `selectedOption: any` - Currently selected value (matches `option.data`)
- `onChange: (option: DropdownOption) => void` - Selection handler
- `disabled?: boolean` - Disable dropdown

**DropdownOption interface:**
```typescript
interface DropdownOption {
  label: string;      // Display text
  data: any;          // Value (can be any type)
}
```

## Navigation

### Adding Routes

Plugins can add full-page routes:

```tsx
import { Router } from '@decky/ui';

// In your plugin initialization
Router.addRoute('/my-plugin/settings', () => <SettingsPage />);

// Navigate to route
import { Navigation } from '@decky/ui';

Navigation.Navigate('/my-plugin/settings');
```

**Example settings page:**
```tsx
import { Focusable, PanelSection, PanelSectionRow } from '@decky/ui';

const SettingsPage: VFC = () => {
  return (
    <Focusable>
      <PanelSection title="Plugin Settings">
        <PanelSectionRow>
          <ToggleField
            label="Feature 1"
            checked={feature1}
            onChange={setFeature1}
          />
        </PanelSectionRow>
      </PanelSection>
    </Focusable>
  );
};
```

### Navigation Methods

```typescript
import { Navigation } from '@decky/ui';

// Navigate to route
Navigation.Navigate('/decky/store');

// Navigate back
Navigation.NavigateBack();

// Navigate to game
Navigation.NavigateToGamepadUI();

// Navigate to external URL (opens browser)
Navigation.NavigateToExternalWeb('https://example.com');
```

## Modals and Dialogs

### showModal

Display a modal dialog:

```tsx
import { showModal, ModalRoot, ButtonItem } from '@decky/ui';

const MyPlugin: VFC = () => {
  const handleShowModal = () => {
    showModal(
      <ModalRoot>
        <h1>Modal Title</h1>
        <p>Modal content goes here</p>
        <ButtonItem onClick={() => {}}>
          Close
        </ButtonItem>
      </ModalRoot>
    );
  };

  return (
    <ButtonItem onClick={handleShowModal}>
      Show Modal
    </ButtonItem>
  );
};
```

### Confirmation Dialog

```tsx
import { showModal, ModalRoot, Focusable, ButtonItem } from '@decky/ui';

const showConfirmDialog = (onConfirm: () => void) => {
  showModal(
    <ModalRoot>
      <Focusable>
        <h2>Confirm Action</h2>
        <p>Are you sure you want to proceed?</p>
        <div style={{ display: 'flex', gap: '1rem' }}>
          <ButtonItem onClick={onConfirm}>
            Yes
          </ButtonItem>
          <ButtonItem onClick={() => {}}>
            No
          </ButtonItem>
        </div>
      </Focusable>
    </ModalRoot>
  );
};
```

### Custom Modal

```tsx
import { showModal, ModalRoot, Focusable } from '@decky/ui';

const CustomModal: FC<{ title: string; onClose: () => void }> = ({
  title,
  onClose
}) => {
  return (
    <ModalRoot onCancel={onClose}>
      <Focusable>
        <h1>{title}</h1>
        <div>Custom modal content</div>
        <ButtonItem onClick={onClose}>Close</ButtonItem>
      </Focusable>
    </ModalRoot>
  );
};

// Show it
showModal(<CustomModal title="Settings" onClose={() => {}} />);
```

## Icons and Assets

### Using react-icons

```tsx
import { FaCog, FaCheck, FaTimes } from 'react-icons/fa';
import { PanelSectionRow } from '@decky/ui';

<PanelSectionRow>
  <FaCog /> Settings
</PanelSectionRow>

<PanelSectionRow>
  <FaCheck style={{ color: 'green' }} /> Enabled
</PanelSectionRow>

<PanelSectionRow>
  <FaTimes style={{ color: 'red' }} /> Disabled
</PanelSectionRow>
```

**Popular icon sets:**
- `react-icons/fa` - Font Awesome
- `react-icons/md` - Material Design
- `react-icons/bi` - BoxIcons

### Custom SVG Icons

```tsx
const MyIcon: VFC = () => (
  <svg width="20" height="20" viewBox="0 0 20 20">
    <path d="M10 0 L20 20 L0 20 Z" fill="currentColor" />
  </svg>
);

<PanelSectionRow>
  <MyIcon /> Custom Icon
</PanelSectionRow>
```

### Plugin Icon

Define icon for Quick Access tab:

```tsx
import { FaGamepad } from 'react-icons/fa';
import { VFC } from 'react';
import { Plugin } from '@decky/api';

const MyPlugin: VFC & Plugin = () => {
  return <div>Content</div>;
};

// Set icon
MyPlugin.icon = <FaGamepad />;

export default MyPlugin;
```

### Loading Images

```tsx
// Import from assets
import logo from './assets/logo.png';

<img src={logo} alt="Logo" style={{ width: '100px' }} />

// Or use URL
<img src="https://example.com/image.png" alt="Image" />
```

## Styling and Theming

### Inline Styles

```tsx
<div style={{
  display: 'flex',
  flexDirection: 'column',
  gap: '1rem',
  padding: '1rem',
  backgroundColor: '#1a1a1a',
  borderRadius: '8px',
}}>
  Content
</div>
```

### CSS Modules

**Component.module.css:**
```css
.container {
  display: flex;
  gap: 1rem;
}

.item {
  padding: 0.5rem;
  background: #2a2a2a;
  border-radius: 4px;
}
```

**Component.tsx:**
```tsx
import styles from './Component.module.css';

<div className={styles.container}>
  <div className={styles.item}>Item 1</div>
  <div className={styles.item}>Item 2</div>
</div>
```

### Using Steam's Classes

Access Steam's internal CSS classes:

```tsx
import { quickAccessMenuClasses } from '@decky/ui';

<div className={quickAccessMenuClasses.PanelSection}>
  Uses Steam's styling
</div>
```

### Global CSS Injection

Inject custom CSS into Steam's UI:

```tsx
import { useEffect } from 'react';

const MyPlugin: VFC = () => {
  useEffect(() => {
    // Inject CSS
    const style = document.createElement('style');
    style.textContent = `
      .my-custom-class {
        color: #00ff00;
      }
    `;
    document.head.appendChild(style);

    // Cleanup
    return () => {
      document.head.removeChild(style);
    };
  }, []);

  return <div className="my-custom-class">Green text</div>;
};
```

**Via backend API:**
```typescript
import { DeckyBackend } from '@decky/api';

await DeckyBackend.call('utilities/inject_css_into_tab', `
  .custom-steam-override {
    background: red !important;
  }
`);

// Remove later
await DeckyBackend.call('utilities/remove_css_from_tab', 'my-css-name');
```

### Color Palette

Steam Deck uses a dark theme with these common colors:

```css
/* Background shades */
--bg-primary: #0e141b;
--bg-secondary: #1a1f2c;
--bg-tertiary: #23272f;

/* Text */
--text-primary: #dcdedf;
--text-secondary: #8b929a;
--text-muted: #677075;

/* Accent */
--accent-blue: #1a9fff;
--accent-green: #5ba32b;
--accent-red: #d94126;
--accent-yellow: #cfb247;
```

Use these in your styles:
```tsx
<div style={{
  background: '#1a1f2c',
  color: '#dcdedf',
  padding: '1rem',
  borderRadius: '8px'
}}>
  Content
</div>
```

## Advanced Patterns

### Custom Hooks

```tsx
import { useState, useEffect } from 'react';
import { callable } from '@decky/api';

const getStatus = callable<[], { online: boolean }>('get_status');

function useServerStatus() {
  const [status, setStatus] = useState({ online: false });
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const fetchStatus = async () => {
      setLoading(true);
      const result = await getStatus();
      setStatus(result);
      setLoading(false);
    };

    fetchStatus();
    const interval = setInterval(fetchStatus, 5000);

    return () => clearInterval(interval);
  }, []);

  return { status, loading };
}

// Use in component
const MyPlugin: VFC = () => {
  const { status, loading } = useServerStatus();

  if (loading) return <div>Loading...</div>;

  return <div>Server is {status.online ? 'online' : 'offline'}</div>;
};
```

### Context for Plugin State

```tsx
import { createContext, useContext, useState, VFC, ReactNode } from 'react';

interface PluginState {
  count: number;
  increment: () => void;
}

const PluginContext = createContext<PluginState | undefined>(undefined);

const PluginProvider: FC<{ children: ReactNode }> = ({ children }) => {
  const [count, setCount] = useState(0);

  const increment = () => setCount(c => c + 1);

  return (
    <PluginContext.Provider value={{ count, increment }}>
      {children}
    </PluginContext.Provider>
  );
};

const usePlugin = () => {
  const context = useContext(PluginContext);
  if (!context) throw new Error('usePlugin must be used within PluginProvider');
  return context;
};

// Usage
const Counter: VFC = () => {
  const { count, increment } = usePlugin();
  return <ButtonItem onClick={increment}>Count: {count}</ButtonItem>;
};

const MyPlugin: VFC = () => (
  <PluginProvider>
    <Counter />
  </PluginProvider>
);

export default MyPlugin;
```

### Conditional Rendering

```tsx
const MyPlugin: VFC = () => {
  const [mode, setMode] = useState<'simple' | 'advanced'>('simple');

  return (
    <PanelSection title="Settings">
      <PanelSectionRow>
        <DropdownItem
          label="Mode"
          menuLabel="Select Mode"
          rgOptions={[
            { label: 'Simple', data: 'simple' },
            { label: 'Advanced', data: 'advanced' },
          ]}
          selectedOption={mode}
          onChange={(opt) => setMode(opt.data)}
        />
      </PanelSectionRow>

      {mode === 'simple' ? (
        <PanelSectionRow>
          <ToggleField label="Enable" checked={enabled} onChange={setEnabled} />
        </PanelSectionRow>
      ) : (
        <>
          <PanelSectionRow>
            <SliderField label="Value 1" value={v1} onChange={setV1} />
          </PanelSectionRow>
          <PanelSectionRow>
            <SliderField label="Value 2" value={v2} onChange={setV2} />
          </PanelSectionRow>
        </>
      )}
    </PanelSection>
  );
};
```

### Lists and Iteration

```tsx
const items = ['Item 1', 'Item 2', 'Item 3'];

<PanelSection title="Items">
  {items.map((item, index) => (
    <PanelSectionRow key={index}>
      <Field label={item}>
        <ButtonItem onClick={() => handleClick(item)}>
          Action
        </ButtonItem>
      </Field>
    </PanelSectionRow>
  ))}
</PanelSection>
```

### Error Boundaries

```tsx
import { Component, ErrorInfo, ReactNode } from 'react';

interface Props {
  children: ReactNode;
}

interface State {
  hasError: boolean;
  error?: Error;
}

class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    console.error('[Plugin] Error:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return (
        <PanelSection title="Error">
          <PanelSectionRow>
            <div style={{ color: 'red' }}>
              Something went wrong: {this.state.error?.message}
            </div>
          </PanelSectionRow>
        </PanelSection>
      );
    }

    return this.props.children;
  }
}

// Use it
const MyPlugin: VFC = () => (
  <ErrorBoundary>
    <YourComponent />
  </ErrorBoundary>
);
```

## Summary

Decky UI development combines:

1. **React components** for structure and logic
2. **@decky/ui** for Steam-styled components
3. **react-icons** for icons
4. **CSS** for custom styling
5. **Navigation API** for routing
6. **Modal API** for dialogs

The goal is to create interfaces that **feel native** to the Steam Deck while providing powerful functionality to users.

For practical examples, see [Example Plugins](example_plugins.md).

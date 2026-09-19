# API Reference Overview

Welcome to the `react-hook-lab` API Reference. 

Because we have dozens of hooks spanning completely different use cases, we've broken the documentation down into highly focused categories. 

Select a category below to view detailed code examples and parameters for each hook.

---

### ⏱️ [Async & Timing](Async-and-Timing)
Hooks for managing timeouts, intervals, debouncing, throttling, and asynchronous API calls safely without stale closures.
* [`useAsync`](useAsync)
* [`useAsyncDebounce`](useAsyncDebounce)
* [`useDebounce`](useDebounce)
* [`useThrottle`](useThrottle)
* [`useInterval`](useInterval)
* [`useTimeout`](useTimeout)
* [`useTimezone`](useTimezone)

### 🌐 [Browser & DOM](Browser-and-DOM)
Hooks for securely interacting with the user's browser, hardware, and the DOM.
* [`useTabVisibility`](useTabVisibility)
* [`usePip`](usePip)
* [`useFileSystem`](useFileSystem)
* [`useClipboard`](useClipboard)
* [`useOnlineStatus`](useOnlineStatus)
* [`useDownload`](useDownload)
* [`useNotifications`](useNotifications)
* [`useCamera`](useCamera)
* [`useMicrophone`](useMicrophone)
* [`useLocation`](useLocation)
* [`useIdle`](useIdle)
* [`useClickOutside`](useClickOutside)
* [`useElementSize`](useElementSize)
* [`useIntersectionObserver`](useIntersectionObserver)
* [`useResizeObserver`](useResizeObserver)
* [`useWidth`](useWidth)
* [`useURL`](useURL)
* [`useFullscreen`](useFullscreen)

### 💾 [State Management](State-Management)
Hooks for syncing state globally across components, tabs, or local storage. Also includes powerful state primitives.
* [`useResource`](useResource)
* [`useResourceCompose`](useResourceCompose)
* [`useSharedState`](useSharedState)
* [`useIndexedDB`](useIndexedDB)
* [`useLocalStorage`](useLocalStorage)
* [`useSessionStorage`](useSessionStorage)
* [`useCookie`](useCookie)
* [`useDeepClone`](useDeepClone)
* [`useDeepMemo`](useDeepMemo)
* [`useBoolean`](useBoolean)
* [`useCounter`](useCounter)
* [`usePrevious`](usePrevious)
* [`useToggle`](useToggle)

### 🐛 [Debugging & Utilities](Debugging-and-Utilities)
Advanced hooks and standalone utilities for profiling renders and deeply comparing/cloning data.
* [`useRenderReason`](useRenderReason) (Diagnose Wasted Renders)
* [`deepClone`](deepClone) (Standalone Utility)
* [`deepEqual`](deepEqual) (Standalone Utility)

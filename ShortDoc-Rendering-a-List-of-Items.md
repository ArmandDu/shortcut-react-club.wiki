# Rendering a List of Items

## Core Concepts
React can render an array to the DOM but it needs to meet some criteria:
- the content of the array must be React Elements
- each element must have a unique "key" prop to be identifiable to each other


About the key prop:
- The key prop is not passed to the component, it is used to tell React which element in the array changed.
- The key must be unique within the array.
- If your array can be reordered, you can't use the element position as a key.

## Usage
```javascript
import React from "react";


export const Gallery = (props) => {
    const { pictures } = props;

    return (
        <div className="gallery">
            {pictures.map(pict => (
                <div key={pict.id} className="card">
                    <img src={pict.src} alt={pict.alt} />
                </div>
            ))}
        </div>
    )
}
```
## Purpose
This section outlines the structure of the Firestore collections used in the Nadatrace App. The schemas are represented using JSON Schema format and describe the required structure, types, and validation rules for each document in the database.


***
<html>
<body>
<!--StartFragment--><h3 data-start="489" data-end="515" class="">Collection: <code data-start="508" data-end="515">users</code></h3>
<p data-start="517" data-end="600" class="">Each document in this collection represents a registered user of the Nadatrace App.</p>
<h4 data-start="602" data-end="618" class=""><strong data-start="607" data-end="618">Fields:</strong></h4>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">
Field Name | Type | Format | Description
-- | -- | -- | --
birthdate | string | date-time | Timestamp representing the user’s date of birth. Stored as Firestore Timestamp.
created_time | string | date-time | The exact time the user account was created in Firestore. Used for analytics and auditing.
display_name | string | — | The user’s chosen display name in the app UI.
email | string | email | The user’s email address. Must be a valid email format.
photo_url | string | uri | Direct URL to the user's profile picture. Typically stored in Firebase Storage or imported via OAuth providers.
uid | string | — | Unique identifier assigned by Firebase Auth. Used as the document ID and for referencing users across collections.

</div></div>
<h4 data-start="1523" data-end="1549" class=""><strong data-start="1528" data-end="1549">Example Document:</strong></h4>
<pre class="overflow-visible!" data-start="1550" data-end="1804"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">json</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"birthdate"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2002-05-18T00:00:00Z"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"created_time"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"2025-03-15T12:30:45Z"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"display_name"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"Taisa"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"email"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"taisa@example.com"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"photo_url"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"https://firebasestorage.googleapis.com/v0/b/.../profile.jpg"</span></span><span><span class="hljs-punctuation">,</span></span><span>
  </span><span><span class="hljs-attr">"uid"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"abc123XYZ"</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<!--EndFragment-->
</body>
</html>

`{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://nadatrace.app/schemas/nps-response.json",
  "title": "NPS Response Document",
  "type": "object",
  "properties": {
    "uid": {
      "type": "string",
      "pattern": "^/users/[A-Za-z0-9_-]+$",
      "description": "Reference path to the user document"
    },
    "rating": {
      "type": "string",
      "description": "NPS score, possibly with emoji"
    },
    "responseText": {
      "type": "string",
      "description": "User's free-form response"
    }
  },
  "required": ["uid", "rating", "responseText"]
}
`
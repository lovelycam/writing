# findNeedles()

```java
public static void findNeedles(String haystack, String[] needles)
```

Counts how often each string in `needles` appears as a whole word in `haystack`, then prints the counts.

## Parameters

Parameter | Description
------------ | -------------
`haystack` | The string to be searched.
`needles` | The string array values to search for.

## Output
The method returns nothing (`void`). It prints each string in `needles`, in array order, with the number of times it was found.

## Exceptions
The method throws a `NullPointerException` if `haystack`, `needles`, or any element of `needles` is `null`.

## Usage
```java
String haystack = "usha emily usha";
String[] needles = {"usha", "emily", "jason", "anand"};
findNeedles(haystack, needles);
```

The following is printed in the console:

```text
usha: 2
emily: 1
jason: 0
anand: 0
```

## Matching Rules
Matching is case-sensitive and whole-word. Words are separated by spaces, quotation marks (single or double), tabs, new lines, carriage returns, form feeds, or backspaces.

Other punctuation is part of the word. For example, in `"usha, emily."`, the words are `usha,` and `emily.`, so searching for `usha` or `emily` finds no match.

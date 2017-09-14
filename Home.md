Welcome to the CppTrimProposal wiki!

# Design Issues

## Which characters to trim?

Possible answers:

* Locale-specific whitespace (as per boost)
* Characters for which std::isspace is true
* Spaces and tabs only
* A user-supplied list
* Maybe more than one of the above (e.g. one of the first 3 plus a
user-supplied list).

I'm thinking we therefore have a basic version:

    template<Container C>
    void trim(C& c); // trim in place, using std::isspace

    template<Container C>
    Container trim_copy(C&& c); // create a copy, using std::isspace

And then the following extras, with `_copy` variants:

    template<Container C>
    void trim(C& c,std::locale& loc); // trim in place, using
    std::isspace(x,loc);

    template<Container C,Container C2>
    void trim(C& c,C2&& characters); // trim in place, using supplied character list

    template<Container C,Predicate P>
    void trim(C& c,P pred); // trim in place, using supplied predicate

Plus `_left` and `_right` variants that only trim at the specified end.

## Semantics for the `_copy` versions

The initial implementation has the `_copy` versions create a new container of the same type as the supplied one. Is this what we want?

### How do we support `std::string_view`?

`std::string_view` has caused a lot of discussion recently, with its reference-like semantics. You can't trim in-place with a `string_view`, but you could potentially return a new shorter view in the `_copy` functions. Do we want to do that, or do we want to create a `std::string`?

Also, do we want a specific `std::string_view` overload, so things that are convertible to `std::string_view` can work?

### What about raw `char` pointers?

It would be good if `trim_copy("some literal   ")` would work, but what should it return? A `std::string`? A `std::string_view`?

### How about a `trim_view` set of functions?

We could specify `trim_copy` to always copy, and provide overloads for `string_view` and `const char*` that created `std::string` objects. We could then provide a set of `trim_view` functions that always return a `string_view` (and therefore only accepts `std::string`, `std::string_view` or `const char*` arguments).

## Naming

* Basic function: `trim`
* Trim from start only: `trim_left` vs `ltrim` vs `trim_start`
* Trim from end only: `trim_right` vs `rtrim` vs `trim_end`
* Copying: `trim_copy`, `trim_left_copy` vs `trim_copy_left` vs `ltrim_copy` vs ???

## Concepts

What C++-20 concepts do we need? Even looking at C++17, we need to think about whether we're supporting trimming of `vector`s or `list`s as well as `string`s, and containers of non-characters (with a suitable custom whitespace list or predicate). What constraints do we want to put on the list-of-whitespace-characters vs the "string" being trimmed?
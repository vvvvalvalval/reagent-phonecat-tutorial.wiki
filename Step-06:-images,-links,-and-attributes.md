**[Browse code](https://github.com/vvvvalvalval/reagent-phonecat-tutorial/blob/step-6/src/cljs/reagent_phonecat_tutorial/core.cljs#L1) - [Diff](https://github.com/vvvvalvalval/reagent-phonecat-tutorial/compare/step-5...step-6#diff-0bf18c482292a447479e4cfbf8a64631) - [Live demo](http://reagent-phonecat-tutorial.s3-website-us-east-1.amazonaws.com/step-06/)**

_To reset your workspace for this step, run_ `git checkout step-6`.

***

We'll make our highly-functional app more friendly by adding images, links and CSS styling.

Most of the changes are on the `phone-item` component:

```clojure
(defn <phone-item> "An phone item component"
  [{:keys [name snippet id imageUrl] :as phone}]
  (let [phone-page-href (str "#/phones/" id)]
    [:li {:class "thumbnail"}
     [:a.thumb {:href phone-page-href} [:img {:src imageUrl}]]
     [:a {:href phone-page-href} name]
     [:p snippet]]))
```

- As we've already seen, Reagent lets us declare HTML attributes as plain Clojure maps
- There is also a shorthand notation for CSS classes, e.g `[:div.my-class]`
- The link of the phone points to a page that does not exist yet.

## Summary

This step was quite small, but it was the deep breath before the plundge. In the **[next step](https://github.com/vvvvalvalval/reagent-phonecat-tutorial/wiki/Step-07:-routing)**, we'll learn about _routing_.
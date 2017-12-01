Welcome to the Gendry wiki!

English|[中文](https://github.com/didichuxing/Gendry/wiki/%E4%B8%BA%E4%BB%80%E4%B9%88%E8%A6%81%E5%BC%80%E5%8F%91Gendry)

Before `Gendry` was published, one of my colleagues asked me:

> Looks like it's yet another sql builder, is it worthwhile?

I couldn't answer him right away, because actually, the answer for many questions is not simply the Yes or No.As for me,I try my best to avoid unnecessary duplication effort, and I advocated in my daily work that:
* Use standard library if possible 
* Use third party library on github if needed
* Add feature to widely used library if it can't resolve our problem perfectly

As you can see on [awesome-go](), there are already many database related libraries out of box, why we still make a new one?

#### Dislike ORM
I don't mean ORM is bad or something, it's just a matter of taste.In fact, ORM has a huge number of fans, and libs like [GORM](https://github.com/jinzhu/gorm) and [begoo](https://github.com/astaxie/beego/tree/master/orm) are both widely used.But because of the high level encapsulation, people may often not aware of what an API actually does，what `obj.Save()` does, what `obj.HasOne` does, etc.In short, high level encapsulation could provide semantic APIs helping build sqls, very `Object-oriented` but would make people confused somehow. And with the development of your business, database would become the bottleneck of your system, fragile and unstable when under too much pressure.So the optimization to sql is likely to be on agenda.While due to the abstraction ORM provide, the optimization task gets harder if you're not very familiar with those libs.In fact, optimizing sql manually itself breaks down the properties of `Object-oriented`.What's more, a very dense and detailed documentation makes me headache.I just want to make it easier when operating database, why I have to learn so many concepts in the beginning.

#### SQL Builder
If not ORM, we took sql builders into account, and we investigated some `high-quality` libs on github.The `high-quality` means:
* High Star count
* Many closed issues
* Full Test coverage

The order above is also my judgement of high quality lib.Actually high star count couldn't insure the quality of a lib, but the more stars it has the more likely it would be used in production, and more likely to find potential bugs and fix it, which means more robust.When we started to develop this lib in the early time of 2016, there were not so many related libs as nowadays, or at least they were not as good as they are now.And an important thing which is also the biggest difference between Gendry and others is noninvasive.Most libs are invasive, that is, they not only forge sqls but also execute sqls which requires holding the `*sql.DB` object.You'll get sucked if you want to do something special when the lib doesn't provide such an API and you couldn't access `*sql.DB` directly.But actually it's not a very serious problem because there're still many ways to deal with it.But why we didn't choose any one of them is that:
* They're not good enough `at that time`(lack of docs, examples, tests)
* Provide too many APIs

Maybe you'll ask, does too many APIs matter? As far as I'm concerned, **it matters**.More APIs means more complexity, though it maybe also means more functionalities, but you have to learn more concepts before using it as well.For me,I'd better spend my time learning standard libraries rather kinds of third party libs.Third party libs varies from projects to projects, they may become obsolete(front-end developer maybe more able to be aware of this), but standard library is always the same.More APIs also make a lib unclear, what exactly it should do as a sql builder? And it also has the same problem that when people want to do some special optimization, things will get hard if they can't access `*sq.DB` directly, especially in my company [didi](http://www.didichuxing.com/en/). Our databases are always under much pressure and we have to use them very cautiously, can our sqls make use of index or things like that.
Among sql builders on github, [dotsql](https://github.com/gchaincl/dotsql) is a pretty good one.It decouples the sql and our codes.It's great because in this way, it's very convenient for DBA to review your sqls, make them safe and efficient.Decoupling sql and codes is widely used in JAVA and C++ projects, but it also has several disadvantages, one of those is:
* In programing when people want to refer a sql , he can just use the alias to the specify the sql, and then fill placeholders in that sql.But if the sql contains many placeholders say 6 or even more, it's hard for programer to remember which placeholder is filled by which variable.

And for queries like `where in`, in many cases you can't predict how many placeholders there would be.Actually it often depends on the result of the last query.Dealing with `where in` queries specifically may work but when considered go doesn't support syntax like `db.Query(db, "alias", varA, sliceB... , varC)`,I give it up.

#### pure SQL
We had a discussion for this, many of my colleagues supported pure sql.It's convenient for DBA to review and easy to optimize manually.But pure sql means you must write every sql which would be used.Whenever add or abandon a select field you need to write a new sql no matter if they share the same `where` segment.And for the `in-like` queries, you can't write it either.

---

Generally speaking, we think a well-designed sql builder should be:
* Simple, few concepts, it can't be better if people can use it without document, examples are enough
* noninvasive, user use standard library and our library just help filling the parameters
* After satisfying two rules above, make it as user-friendly as possible, reduce their codes as much as possible

`Twenty-eight` law is the impulsion of the encapsulation, In most cases some parameters of an API aren't needed, and some cases don't need special dealing.By encapsulating a high level API, we can ease some difficulties.And for the rest scenarios, we can easily abandon the encapsulation and use more primitive API to handle those cases.
Like `Client` of `net/http` in standard library, many people think it's very inconvenient.Each time before sending a request we have to fill a `Request` struct which contains a huge amount of fields, though just a few fields we may care but it brings burdens for us.But because it belongs to standard library, which means it is a part of the Go language, it must support any kind of usage.For us, in most cases we don't need set complex headers, we don't need hijacker so we can simply use the `Get` or `PostForm` in `net/http` or encapsulate our owns if needed.Remember,
> avoid complex encapsulation

if your API support too many functions which means it needs more parameters to control its behavior, and very often people don't have that much variables to fill those parameters, it'll make people puzzled.Considering the same complexity, people have no reason to choose your lib rather than standard library.So I think it's in vain to develop a complex library with too many functionalities.What a library should do is using the least APIs to cover the most common scenarios.

So you can see, it's really hard to answer the question at the beginning of the article.On one hand we don't like highly encapsulated ORM, on the other hand available sql builders are either too complex or overcoupling. And considering developing a sql builder is pretty easy we chose to make a new one according to our aesthetic.

Gendry is stable and used in many projects in our company, it's a tiny library, we will very happy if it can ease your work can let you go off work earlier 
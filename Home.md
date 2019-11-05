# [LifeFind](https://github.com/AlephAlpha/LifeFind)
A simple and naïve Game of Life pattern searcher written in Wolfram Language.

这是个用来搜索生命游戏（以及别的 Life-like 的元胞自动机）里的图样的 Mathematica 包。搜索方式是把图样要满足的条件看成一个 [SAT 问题](https://en.wikipedia.org/wiki/Boolean_satisfiability_problem)，然后用 Mathematica 自带的 [`SatisfiabilityInstances`](http://reference.wolfram.com/language/ref/SatisfiabilityInstances.html) 函数求解。灵感来自 Oscar Cunningham 写的 [Logic Life Search](https://github.com/OscarCunningham/logic-life-search)。

这个包就是写着玩的，搜索速度慢得离谱，完全无法搜索周期稍大的图样。如果需要实用一点的搜索工具，推荐使用 [Logic Life Search](https://github.com/OscarCunningham/logic-life-search)（可搜各种图样），或者 [ntzfind](https://github.com/rokicki/ntzfind)（专搜飞船）。更多搜索工具见[《生命游戏搜索程序汇总》](https://www.jianshu.com/p/81c90ba597ea)。

我不怎么懂编程，代码肯定有很多 bug。遇到问题欢迎来提 [issue](https://github.com/AlephAlpha/LifeFind/issues)。

具体的用法请点以下的链接。

* __[[下载与安装]]__
* __[[搜索图样]]__

  用来搜索图样的 `SearchPattern` 和 `LifeFind` 两个函数支持以下选项：
  * [["Rule"|搜索图样#rule]]
  * [["Symmetry"|搜索图样#symmetry]]
  * [["Agar"|搜索图样#agar]]
  * [["Changing"|搜索图样#changing]]
  * [["Periodic"|搜索图样#periodic]]
  * [["RandomArray"|搜索图样#randomarray]]
  * [["KnownCells"|搜索图样#knowncells]]
  * [["OtherConditions"|搜索图样#otherconditions]]
* __[[搜索图样与规则]]__

  在 `"Rule"` 选项设为 `""` 时，`SearchPattern` 和 `LifeFind` 两个函数搜索的是未指定的规则，此时它们还支持以下的规则：
  * [["Hexagonal"|搜索图样与规则#hexagonal]]
  * [["Totalistic"|搜索图样与规则#totalistic]]
  * [["Generations"|搜索图样与规则#generations]]
  * [["KnownRules"|搜索图样与规则#knownrules]]
* __[[其它函数]]__

  除了 `LifeFind`，包里还有别的一些函数：
  * [[RuleNumber|其它函数#rulenumber]]
  * [[ToRLE|其它函数#torle]]
  * [[FromRLE|其它函数#fromrle]]
  * [[FromAPGCode|其它函数#fromapgcode]]
  * [[PlotAndPrintRLE|其它函数#plotandprintrle]]
  * [[Predecessor|其它函数#predecessor]]
  * [[CA|其它函数#ca]]
  * [[ExportGIF|其它函数#exportgif]]
  * [[ExportSpaceshipGIF|其它函数#exportspaceshipgif]]
  * [[PatternRules|其它函数#patternrules]]
  * [[ToRuleString|其它函数#torulestring]]
  * [[$Rule|其它函数#rule]]
* [范例](https://alephalpha.github.io/posts/18a3d91c/)
# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős’s bound for distinct products of a fixed number of elements

## Original statement

    For each fixed positive integer $r$, do there exist a real constant $C_r>0$ and an integer threshold $N_r$ such that every admissible $A\subseteq\{1,\ldots,n\}$ with $n\ge N_r$ satisfies the following bound?
    
    $$
    |A|\le \pi(n)+C_r n^{(r+1)/(2r)}
    $$

## Source or original work

    Paul Erdős, Problems and results on combinatorial number theory, 1973, section 10, printed page 131, equation (10.3).

## Definitions and assumptions

    A set $A$ is admissible if any two different $r$-element subsets of $A$ have different products. The two subsets may share elements. Here $\pi(n)$ counts primes at most $n$.

## Source attribution

Authors: Paul Erdős

Location: Paul Erdős, Problems and results on combinatorial number theory, 1973, section 10, printed page 131, equation (10.3).

Paul Erdős posed the bound and recorded the case of products of two elements. The exact-size subset convention and the stated exponent follow the second question in Erdős Problems 425.

Previous manuscript commit: `8d169ec7b1b28320b8d75a0ba6ccaea655246ec8`

## 中文题名

埃尔德什关于固定项数乘积互异的大小上界猜想

## 中文题面

对每个固定的正整数 $r$，是否存在实常数 $C_r>0$ 和整数阈值 $N_r$，使得当 $n\ge N_r$ 时，每个符合假设的 $A\subseteq\{1,\ldots,n\}$ 都满足下式？

$$
|A|\le \pi(n)+C_r n^{(r+1)/(2r)}
$$

## 中文假设

要求 $A$ 的任意两个不同的 $r$ 元子集的元素乘积不同。两个子集可以有公共元素。记 $\pi(n)$ 为不超过 $n$ 的素数个数。

## 中文来源说明

保罗·埃尔德什，《组合数论中的问题与结果》，1973 年，第 10 节，印刷第 131 页，式（10.3）。

## Mathematical value

The proposition fixes the exponent and allows the constant and threshold to depend on the number of factors.

## 中文价值说明

命题固定了误差项的指数，并允许常数和起始阈值依赖乘积的项数。

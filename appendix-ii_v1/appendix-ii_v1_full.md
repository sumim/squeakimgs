Text extracted via OCR from 'APPENDIX II: SMALLTALK INTERPRETER DESIGN' in The Early History of Smalltalk [Kay 1993/1996, [https://tinlizzie.org/VPRIPapers/hc_smalltalk_history.pdf](https://tinlizzie.org/VPRIPapers/hc_smalltalk_history.pdf)].

  



> **残すバグ（v2）＝ send-back（`^`）が sender へ `e` を戻さず、本文の sender/receiver 両 PC 対称の記述と不一致**
> （コードにコメント追記。原本喪失・記憶からの再構成である旨: [fonc 返信](https://www.mail-archive.com/fonc@vpri.org/msg03121.html)）。
> - 対応する v0（diplomatic 全文）＝[[appendix-ii_v0_full]]。図コード単体の v0＝[[appendix-ii_v0_print]]（v1 の図コードは本ファイルに一本化）。
> - 照合記録＝[[appendix-ii_校閲メモ]]。方針: v1 は理解の補助・canon は v0／原典 PDF（[[hc_smalltalk_history_appendix-ii.pdf]]）。v0→v1 の修正点一覧＝[[appendix-ii_v1_typofix]]。

**APPENDIX II: SMALLTALK INTERPRETER DESIGN**


When I set out to win the bet, I realized that many of the details that have to be stated explicitly in McCarthy’s elegant scheme can be _finessed_. For example, if there were objects that could handle various kinds of partial message receipt, such as _evaluated_, _unevaluated_, _literal_, and the like, then there would be no need to put any of those details in the _eval_. This is analogous to not having cond as a “special form,” but instead to finding a basic building block in which COND can be defined like any other subpart.

One way to do this was to use the approach of Dave Fisher, in which the no-man’s land of control structures is made accessible by providing a protected way to access and change the relationships of the static and dynamic environment [Fisher 1970]. In an object-based scheme, the protection can be provided by the objects themselves and many of Fisher's techniques are even easier to use. The effect of all this is to extend the _eval_ by _distributing_ it: both to the individual objects that participate in it and dynamically as the language is extended.

I also decided to ignore the metaphysics of objects even though it was clear that, unlike Simula, in a full blown OOPL classes had to exist at run-time as “first-class” objects—indeed, there should be nothing but first-class objects. So there had to be a “class-class” whose instances were classes, class-class had to be an instance of itself, there had to be a “class-object” that would terminate any subclassing that might be done, and so forth. All of this could be part of the argument concerning what I _didn’t_ have to show to win the bet.

The biggest problem remaining was that I wanted to have a much nicer syntax than LISP and I did not want to use any of my precious “half-page” to write even a simple translator. Somehow the _eval_ had to be designed so that syntax got specified as part of the use of the system, not in its basic definition.

I wanted the interpretation to go from left to right. In an OOP, we can choose to interpret the syntax rule for expressions as meaning: the first element will be evaluated into the instance that will receive the message, and _everything_ that follows will be the message. What should expressions like `a+b` and `cᵢ ← de` mean? From past experience with FLEX, the second of these had a clear rendering in object-oriented terms. The _c_ should be bound to an object, and all of `ᵢ ← de` would be thought of as the message to it. Subscripting and multiplication are implicit in standard mathematical orthography—we need explicit symbols, say “`°`” and “`*`”. This gives us:

```text
receiver  |  message  
     c    |  ° i ← d*e
```  

The message is made up of a literal token “`°`”, an expression to be evaluated in the sender’s context (in this case `i`), another literal token `←`, followed by an expression to be evaluated in the sender’s context (`d*e`). “LISP” pairs are made from two element objects and can be indexed more simply: `c hd`, `c tl`, and `c hd ← foo`, and so forth.

The expression `3+4` seemed more troublesome at first. Did it really make sense to think of it as:

```text
  receiver  |  message
     3      |  + 4
```

We are so used to thinking of “`+`” and “`*`” as operators, function machines. On the other hand, there are many senses of “`+`” and “`*`” that go beyond simple APLish generalizations of scalar operators to arrays—for example in matrix and string algebras. From this standpoint it makes great sense to let the objects in question decide what the token “`+`” means in a particular context. This means that `3+4*5...` should be thought of as `3|+4*5...`, and that the way class number chooses to receive messages should be arranged so that the next subexpression is handled properly. For example, 3 could check to see if a token (like `+` or `*`) follows and then ask to have the rest of the message evaluated to get its next input. This would force `4*5...` to be the new sending, as `4|*5`, and so on. Not only are fewer parentheses needed but proglike sequential evaluation is a byproduct.

By this point I had been able to finesse and argue away most of the programming that seemed to be required of the eval. To summarize:

---

- message receipt would be done by objects in the midst of normal code.
- control structures would be handled by objects that could address the context objects.
- the context objects (that acted like stack frames, schedulers, and so on) could be simulated by standard objects and thus wouldn’t have to be specified in the eval.
- variable dereferencing and storage would be done by having variables be objects and sending them the messages `value` and `←`.
- the evaluation of a code body would be done by starting evaluation of its first item.
- methods would be realized by the control structure in the class code body. This would implement protection, would make the externals of an object entirely virtual, and permit very flexible messaging schemes.
- Smalltalk’s metaphysics would be covered by making everything an object, and didn’t have to be specified now.
- and so forth.

This also means that useful elements such as lists, atoms, control structures, quote, receivers (such as “receive evaluated,” “is the next token this?,” and so on), and the like do not have to be defined in the kernel interpreter, as they can be realized quite simply as instances of normal classes with escapes to metacode.

What seemed to remain for the _eval_ was simply to show off what a message send actually consisted. For this system a send is the equivalent not of a postman delivering a letter, but simply delivering a notice of where the letter was to be found. It is up to the receiving object to do something about it. In fact, it could ignore the request, complain about it, invoke inferential processes elsewhere, or simply handle it with one of its own messages. The final thing I had to do was to extend the uniform syntax idea of _receiver message_ to cover all cases, including message receipt and simple control structures. So, we need some objects to pattern match and evaluate, to return and define, and so on.

The “LISP” code body would not need any escapes to lower-level code and could look something like:

```
(¤hd » (¤← » (^:h) ^h)  “rplaca and car where h is an instance variable”
 ¤tl » (¤← » (^:t) ^t)  “rplacd and cdr where t is an instance variable”
 ¤isPair » (^true)
 ¤length » (t isPair » (^1+t length) ^1)
 ...)                   “etc”
```

**FIGURE 11A.1** Used in the first interpreter definition


|     |            |                                                                      |
| --- | ---------- | -------------------------------------------------------------------- |
| ¤   | eyeball    | looks to see if its message is a literal token in the message stream |
| :   | evl-bind   | evals the next part of message and binds result to its message       |
| ⦂   | unval-bind | picks up next part of message unevaled and binds to its message<br>  |
| ^   | send-back  | returns its value to the sender                                      |
| '   | quote      | overrides any metainterpretation of its message                      |

I hope this is clear enough. For example, if _c_ is bound to a cons pair,

`c hd ← 3 + 4`

would be dealt with as follows: Control is passed to that object and the first test is to see if the symbol `hd` appears in the message (`¤hd »`). It does. The next check is for an “assignment” token (`¤← »`). It is there. Last, we want to evaluate the rest of the message (we get `7`), bind the value to the internal instance variable _h_ and, finally, return this value to the sender (`^:h`). So this is like: (RPLACA C (PLUS 3 4)).

This is getting a little ahead of the story, in that not all of these ideas were thought out in this detail, but I want to show the context in which I was thinking, and it seemed quite clear at the time that things would come out all right if I pushed in this direction. This stuff is similar to mathematical or musical thinking where many things can be done “ahead of time” if one's intuition whispers that “you're on the right track.” The compass setting felt right; I could “see” that all these things would eventually work out just because of “what objects were.”

To motivate the next part, let us examine the classic evaluation of `3+4` using a _nonrecursive_ evaluator. For code, we use _arrays_ of pointers and expect that some of the pointers will be encoded for literal objects (an old LISP trick). We need good old program counters “PC” that we can bump along over the code. The wrinkle of delayed receipt of message (not evaling and passing arguments at _send_ time) will require us to manipulate _both_ the program counter of the sender and the receiver as the message is reeled in. One way I worked it out was as a before-after diagram for “`3+4`”.

We start in the middle of a method of some class of objects and we need to evaluate “`3+4`”. The essentials of the eval are those that successfully take us into the method of “`3`” in class integer. Because all methods are only in terms of sends and all sends are done in a similar manner, this is enough. It is like an induction proof in which we assume “n” and show how to get to “n+1”.

Note that the various auxiliary objects (such as ‘peek’) have to responsibly move the sender's program counter when receiving part of the message.

I have hand-evaluated this nonrecursive version in a number of cases and it seems to work pretty well, but there are probably some bugs. If a reader feels prompted to come up with an even nicer, tidier, and smaller scheme, I would be glad to look at it.

  

**FIGURE 11A.2** Defined when the first “real” implementation was done

|       |          |                                                                                                                                  |
| ----- | -------- | -------------------------------------------------------------------------------------------------------------------------------- |
| to    | define   | like LOGO, except can make a class from its message                                                                              |
| ISNEW | testinst | is true if a new instance has been created                                                                                       |
| =     | equals   | true only if its receiver and parameter are the same object                                                                      |
| »     | then     | receiver=true: evals next part of message and exits<br>receiver=false: skips over the next part of message and continues evaling |
| .     | fence    | “statement” separator. Quits applying its receiver, starts evaling its arg                                                       |


**FIGURE 11A.3** The One Pager

**e** (the environment) will be bound to the current Messenger object 
**result** holds the result of a send, usually to be _applied_ to next part of message

```
eval: if null(e●MSG●(e●PC))     then 'result ← NIL; goto apply;
      if escape(e●MSG●(e●PC))   then goto escapes;
      if atom(e●MSG●(e●PC))     then 'result ← lookupvalue(e,e●MSG●(e●PC)); goto apply;
      if notlist(e●MSG●(e●PC))  then 'result ← e●MSG●(e●PC); goto apply;
evlist: 'e ← Table( CLASS, MESSENGER,
                    SNDR, e,
                    GLOBAL, e●GLOBAL,
                    SELF,   e●SELF,
                    PC,     1,
                    MSG,    e●MSG●(e●PC),
                    RTN,    APPLY);
        goto eval;

apply: 'e ← e●SNDR;
       e●PC ← e●PC + 1;
       if e●PC > length(e●MSG) then goto dispatchrtn;
       if e●MSG●(e●PC) = '.      then e●PC ← e●PC + 1; goto evlist;
       if e●MSG●(e●PC) = '»      then if result = 'false
                                      then e●PC ← e●PC + 2; goto evlist;
                                      else e●PC ← e●PC + 1;
                                           'e ← Table( CLASS,  MESSENGER,
                                                       SNDR, e,
                                                       GLOBAL, e●GLOBAL,
                                                       SELF,   result,
                                                       PC,     1,
                                                       MSG,    e●MSG●(e●PC),
                                                       RTN,    FROMTRUE);
                                           goto eval;
       'e ← Table( CLASS,  MESSENGER,
                   SNDR, e,
                   GLOBAL, e●GLOBAL,
                   SELF,   result,
                   PC,     1,
                   MSG,    result●CLASS●CODE,
                   RTN,    APPLY);

fromTRUE: 'e ← e●SNDR●SNDR; goto dispatchrtn;

fromEYE: putvalue(e●GLOBAL, e●p, result); goto apply;

dispatchrtn: select e●RTN
             case APPLY:    goto apply;
             case FROMTRUE: goto fromTRUE;
             case FROMEYE:  goto fromEYE;

escapes: select e●MSG●(e●PC)+1
         etc...
```

“**Before**”
![[onepager_before_v1.svg]]

“**During**”
![[onepager_during_v1.svg]]
```
to ¤ (metacodefor(if e●SNDR●MSG●(e●SNDR●PC)=e●SNDR●SNDR●MSG●(e●SNDR●SNDR●PC)
                          then bump(e●SNDR●SNDR●PC);result ← TRUE
                          else result ← FALSE;
                          goto apply))
to : p (: p. metacodefor(set up a new context and eval sender))
to ⦂ p v (metacodefor(e●'v ← e●SNDR●SNDR●MSG●(e●SNDR●SNDR●PC);
                          if null(e●'p ← e●SNDR●MSG●(e●SNDR●PC))
                               then result ← v
                                else e●'p ← result ← v;
                          goto apply;))
to ^ b (: b. metacodefor('result ← e●b; goto apply))
```
※ The text describes a symmetric design that moves both the sender’s and receiver’s PCs, but this _send-back_ “`^`” breaks that symmetry (_evl-bind_ “`:`” returns its result passively). Kay notes the original was lost and this paper’s “One Pager” was rebuilt from memory, so it carries several inconsistencies and bugs—this send-back among them: https://www.mail-archive.com/fonc@vpri.org/msg03121.html 

“**After**” ※ In Kay’s original the “After” frame is empty. This reconstruction is conjectural and forms no part of the source.
![[onepager_after_v1.svg]]
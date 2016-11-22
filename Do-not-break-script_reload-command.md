"script_reload" is a very useful console command that recompiles vscript files, like lua, during the middle of the game, meaning it stops you from having to restart the map just to test small LUA changes. But changes to code can break it, causing it to crash the game when used. 

It has most recently been fixed in this PR https://github.com/darklordabc/Dota-2-Redux/pull/472

@TideSofDarK says that avoid breaking it: "Don't ever make a check if modifier is already defined.
simply go for `modifier_name = class({})` with no if/then stuff"
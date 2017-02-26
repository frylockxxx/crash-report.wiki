---- Minecraft Crash Report ----
// I just don't know what went wrong :(

Time: 2/27/17 2:43 PM
Description: Exception while updating neighbours

java.lang.StackOverflowError: Exception while updating neighbours
	at java.security.AccessController.doPrivileged(Native Method)
	at java.lang.ClassLoader.checkPackageAccess(ClassLoader.java:500)
	at net.minecraft.world.World.func_147460_e(World.java:714)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:653)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:651)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:651)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:653)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:650)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:650)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:650)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)


A detailed walkthrough of the error, its code path and all known details is as follows:
---------------------------------------------------------------------------------------

-- Head --
Stacktrace:
	at java.security.AccessController.doPrivileged(Native Method)
	at java.lang.ClassLoader.checkPackageAccess(ClassLoader.java:500)
	at net.minecraft.world.World.func_147460_e(World.java:714)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-285,66,55), Chunk: (at 3,4,7 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)
Stacktrace:
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:653)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:651)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:649)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:651)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:653)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:650)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:650)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:650)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)
	at net.minecraft.world.World.markAndNotifyBlock(World.java:488)
	at net.minecraft.world.World.func_147465_d(World.java:466)
	at net.minecraft.world.World.func_147468_f(World.java:573)
	at thaumcraft.common.blocks.BlockManaPod.func_149695_a(BlockManaPod.java:189)
	at net.minecraft.world.World.func_147460_e(World.java:697)
	at net.minecraft.world.World.func_147459_d(World.java:648)
	at net.minecraft.world.World.func_147444_c(World.java:613)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-286,66,55), Chunk: (at 2,4,7 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-287,66,55), Chunk: (at 1,4,7 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-288,66,55), Chunk: (at 0,4,7 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-289,66,55), Chunk: (at 15,4,7 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-290,66,55), Chunk: (at 14,4,7 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-291,66,55), Chunk: (at 13,4,7 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-292,66,55), Chunk: (at 12,4,7 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-293,66,55), Chunk: (at 11,4,7 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-294,66,55), Chunk: (at 10,4,7 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-295,66,55), Chunk: (at 9,4,7 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-296,66,55), Chunk: (at 8,4,7 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-297,66,55), Chunk: (at 7,4,7 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-298,66,55), Chunk: (at 6,4,7 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-299,66,55), Chunk: (at 5,4,7 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-300,66,55), Chunk: (at 4,4,7 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-301,66,55), Chunk: (at 3,4,7 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-302,66,55), Chunk: (at 2,4,7 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-303,66,55), Chunk: (at 1,4,7 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-304,66,55), Chunk: (at 0,4,7 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-305,66,55), Chunk: (at 15,4,7 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-306,66,55), Chunk: (at 14,4,7 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-307,66,55), Chunk: (at 13,4,7 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-308,66,55), Chunk: (at 12,4,7 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-309,66,55), Chunk: (at 11,4,7 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-310,66,55), Chunk: (at 10,4,7 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-311,66,55), Chunk: (at 9,4,7 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-312,66,55), Chunk: (at 8,4,7 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-313,66,55), Chunk: (at 7,4,7 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-314,66,55), Chunk: (at 6,4,7 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-315,66,55), Chunk: (at 5,4,7 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-316,66,55), Chunk: (at 4,4,7 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-317,66,55), Chunk: (at 3,4,7 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-318,66,55), Chunk: (at 2,4,7 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-319,66,55), Chunk: (at 1,4,7 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-320,66,55), Chunk: (at 0,4,7 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-321,66,55), Chunk: (at 15,4,7 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-322,66,55), Chunk: (at 14,4,7 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-323,66,55), Chunk: (at 13,4,7 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-324,66,55), Chunk: (at 12,4,7 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-325,66,55), Chunk: (at 11,4,7 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-326,66,55), Chunk: (at 10,4,7 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-327,66,55), Chunk: (at 9,4,7 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-328,66,55), Chunk: (at 8,4,7 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-329,66,55), Chunk: (at 7,4,7 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-330,66,55), Chunk: (at 6,4,7 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-331,66,55), Chunk: (at 5,4,7 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-332,66,55), Chunk: (at 4,4,7 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-333,66,55), Chunk: (at 3,4,7 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-334,66,55), Chunk: (at 2,4,7 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-335,66,55), Chunk: (at 1,4,7 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-336,66,55), Chunk: (at 0,4,7 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-337,66,55), Chunk: (at 15,4,7 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-337,66,54), Chunk: (at 15,4,6 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-336,66,54), Chunk: (at 0,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-335,66,54), Chunk: (at 1,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-334,66,54), Chunk: (at 2,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-333,66,54), Chunk: (at 3,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-332,66,54), Chunk: (at 4,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-331,66,54), Chunk: (at 5,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-330,66,54), Chunk: (at 6,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-329,66,54), Chunk: (at 7,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-328,66,54), Chunk: (at 8,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-327,66,54), Chunk: (at 9,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-327,65,54), Chunk: (at 9,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-328,65,54), Chunk: (at 8,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-329,65,54), Chunk: (at 7,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-330,65,54), Chunk: (at 6,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-331,65,54), Chunk: (at 5,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-332,65,54), Chunk: (at 4,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-333,65,54), Chunk: (at 3,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-334,65,54), Chunk: (at 2,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-335,65,54), Chunk: (at 1,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-336,65,54), Chunk: (at 0,4,6 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-337,65,54), Chunk: (at 15,4,6 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-338,65,54), Chunk: (at 14,4,6 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-339,65,54), Chunk: (at 13,4,6 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-340,65,54), Chunk: (at 12,4,6 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-341,65,54), Chunk: (at 11,4,6 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-342,65,54), Chunk: (at 10,4,6 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-343,65,54), Chunk: (at 9,4,6 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-344,65,54), Chunk: (at 8,4,6 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-345,65,54), Chunk: (at 7,4,6 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-346,65,54), Chunk: (at 6,4,6 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-347,65,54), Chunk: (at 5,4,6 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-347,64,54), Chunk: (at 5,4,6 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-347,64,53), Chunk: (at 5,4,5 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-347,65,53), Chunk: (at 5,4,5 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-346,65,53), Chunk: (at 6,4,5 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-345,65,53), Chunk: (at 7,4,5 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-344,65,53), Chunk: (at 8,4,5 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-343,65,53), Chunk: (at 9,4,5 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-342,65,53), Chunk: (at 10,4,5 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-341,65,53), Chunk: (at 11,4,5 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-340,65,53), Chunk: (at 12,4,5 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-339,65,53), Chunk: (at 13,4,5 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-339,66,53), Chunk: (at 13,4,5 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-338,66,53), Chunk: (at 14,4,5 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-337,66,53), Chunk: (at 15,4,5 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-336,66,53), Chunk: (at 0,4,5 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-335,66,53), Chunk: (at 1,4,5 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-334,66,53), Chunk: (at 2,4,5 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-333,66,53), Chunk: (at 3,4,5 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-332,66,53), Chunk: (at 4,4,5 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-331,66,53), Chunk: (at 5,4,5 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-330,66,53), Chunk: (at 6,4,5 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-329,66,53), Chunk: (at 7,4,5 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-329,67,53), Chunk: (at 7,4,5 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-328,67,53), Chunk: (at 8,4,5 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-327,67,53), Chunk: (at 9,4,5 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-326,67,53), Chunk: (at 10,4,5 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-325,67,53), Chunk: (at 11,4,5 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-324,67,53), Chunk: (at 12,4,5 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-323,67,53), Chunk: (at 13,4,5 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-322,67,53), Chunk: (at 14,4,5 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-321,67,53), Chunk: (at 15,4,5 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-320,67,53), Chunk: (at 0,4,5 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-319,67,53), Chunk: (at 1,4,5 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-318,67,53), Chunk: (at 2,4,5 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-317,67,53), Chunk: (at 3,4,5 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-316,67,53), Chunk: (at 4,4,5 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-315,67,53), Chunk: (at 5,4,5 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-314,67,53), Chunk: (at 6,4,5 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-313,67,53), Chunk: (at 7,4,5 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-312,67,53), Chunk: (at 8,4,5 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-311,67,53), Chunk: (at 9,4,5 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-310,67,53), Chunk: (at 10,4,5 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-309,67,53), Chunk: (at 11,4,5 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-308,67,53), Chunk: (at 12,4,5 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-307,67,53), Chunk: (at 13,4,5 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-306,67,53), Chunk: (at 14,4,5 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-305,67,53), Chunk: (at 15,4,5 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-304,67,53), Chunk: (at 0,4,5 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-303,67,53), Chunk: (at 1,4,5 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-302,67,53), Chunk: (at 2,4,5 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-301,67,53), Chunk: (at 3,4,5 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-300,67,53), Chunk: (at 4,4,5 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-299,67,53), Chunk: (at 5,4,5 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-298,67,53), Chunk: (at 6,4,5 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-297,67,53), Chunk: (at 7,4,5 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-296,67,53), Chunk: (at 8,4,5 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-295,67,53), Chunk: (at 9,4,5 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-294,67,53), Chunk: (at 10,4,5 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-293,67,53), Chunk: (at 11,4,5 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-292,67,53), Chunk: (at 12,4,5 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-291,67,53), Chunk: (at 13,4,5 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-290,67,53), Chunk: (at 14,4,5 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-289,67,53), Chunk: (at 15,4,5 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-288,67,53), Chunk: (at 0,4,5 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-287,67,53), Chunk: (at 1,4,5 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-286,67,53), Chunk: (at 2,4,5 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-285,67,53), Chunk: (at 3,4,5 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-284,67,53), Chunk: (at 4,4,5 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-283,67,53), Chunk: (at 5,4,5 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-282,67,53), Chunk: (at 6,4,5 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-281,67,53), Chunk: (at 7,4,5 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-280,67,53), Chunk: (at 8,4,5 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-280,68,53), Chunk: (at 8,4,5 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-279,68,53), Chunk: (at 9,4,5 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-278,68,53), Chunk: (at 10,4,5 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-277,68,53), Chunk: (at 11,4,5 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-276,68,53), Chunk: (at 12,4,5 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-275,68,53), Chunk: (at 13,4,5 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-274,68,53), Chunk: (at 14,4,5 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-273,68,53), Chunk: (at 15,4,5 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-272,68,53), Chunk: (at 0,4,5 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-271,68,53), Chunk: (at 1,4,5 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-270,68,53), Chunk: (at 2,4,5 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-269,68,53), Chunk: (at 3,4,5 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-268,68,53), Chunk: (at 4,4,5 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-267,68,53), Chunk: (at 5,4,5 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-266,68,53), Chunk: (at 6,4,5 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-265,68,53), Chunk: (at 7,4,5 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-264,68,53), Chunk: (at 8,4,5 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-263,68,53), Chunk: (at 9,4,5 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-262,68,53), Chunk: (at 10,4,5 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-261,68,53), Chunk: (at 11,4,5 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-260,68,53), Chunk: (at 12,4,5 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-260,68,54), Chunk: (at 12,4,6 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-259,68,54), Chunk: (at 13,4,6 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-259,67,54), Chunk: (at 13,4,6 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-258,67,54), Chunk: (at 14,4,6 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-258,66,54), Chunk: (at 14,4,6 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-257,66,54), Chunk: (at 15,4,6 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-256,66,54), Chunk: (at 0,4,6 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-256,66,55), Chunk: (at 0,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-255,66,55), Chunk: (at 1,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-254,66,55), Chunk: (at 2,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-253,66,55), Chunk: (at 3,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-252,66,55), Chunk: (at 4,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-251,66,55), Chunk: (at 5,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-250,66,55), Chunk: (at 6,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-249,66,55), Chunk: (at 7,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-248,66,55), Chunk: (at 8,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-247,66,55), Chunk: (at 9,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-246,66,55), Chunk: (at 10,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-245,66,55), Chunk: (at 11,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-244,66,55), Chunk: (at 12,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-243,66,55), Chunk: (at 13,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-242,66,55), Chunk: (at 14,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-241,66,55), Chunk: (at 15,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-240,66,55), Chunk: (at 0,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-239,66,55), Chunk: (at 1,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-238,66,55), Chunk: (at 2,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-237,66,55), Chunk: (at 3,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-236,66,55), Chunk: (at 4,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-235,66,55), Chunk: (at 5,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-234,66,55), Chunk: (at 6,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-233,66,55), Chunk: (at 7,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-232,66,55), Chunk: (at 8,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-231,66,55), Chunk: (at 9,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-230,66,55), Chunk: (at 10,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-229,66,55), Chunk: (at 11,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-228,66,55), Chunk: (at 12,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-227,66,55), Chunk: (at 13,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-226,66,55), Chunk: (at 14,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-225,66,55), Chunk: (at 15,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-224,66,55), Chunk: (at 0,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-223,66,55), Chunk: (at 1,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-222,66,55), Chunk: (at 2,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-221,66,55), Chunk: (at 3,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-220,66,55), Chunk: (at 4,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-219,66,55), Chunk: (at 5,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-218,66,55), Chunk: (at 6,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-217,66,55), Chunk: (at 7,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-216,66,55), Chunk: (at 8,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-215,66,55), Chunk: (at 9,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-214,66,55), Chunk: (at 10,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-213,66,55), Chunk: (at 11,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-213,67,55), Chunk: (at 11,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-214,67,55), Chunk: (at 10,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-215,67,55), Chunk: (at 9,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-216,67,55), Chunk: (at 8,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-217,67,55), Chunk: (at 7,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-218,67,55), Chunk: (at 6,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-219,67,55), Chunk: (at 5,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-220,67,55), Chunk: (at 4,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-221,67,55), Chunk: (at 3,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-222,67,55), Chunk: (at 2,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-223,67,55), Chunk: (at 1,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-224,67,55), Chunk: (at 0,4,7 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-225,67,55), Chunk: (at 15,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-226,67,55), Chunk: (at 14,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-227,67,55), Chunk: (at 13,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-228,67,55), Chunk: (at 12,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-229,67,55), Chunk: (at 11,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-230,67,55), Chunk: (at 10,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-231,67,55), Chunk: (at 9,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-232,67,55), Chunk: (at 8,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-233,67,55), Chunk: (at 7,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-234,67,55), Chunk: (at 6,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-235,67,55), Chunk: (at 5,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-236,67,55), Chunk: (at 4,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-237,67,55), Chunk: (at 3,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-238,67,55), Chunk: (at 2,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-239,67,55), Chunk: (at 1,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-240,67,55), Chunk: (at 0,4,7 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-241,67,55), Chunk: (at 15,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-242,67,55), Chunk: (at 14,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-243,67,55), Chunk: (at 13,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-244,67,55), Chunk: (at 12,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-245,67,55), Chunk: (at 11,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-246,67,55), Chunk: (at 10,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-247,67,55), Chunk: (at 9,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-248,67,55), Chunk: (at 8,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-249,67,55), Chunk: (at 7,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-250,67,55), Chunk: (at 6,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-251,67,55), Chunk: (at 5,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-252,67,55), Chunk: (at 4,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-253,67,55), Chunk: (at 3,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-254,67,55), Chunk: (at 2,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-255,67,55), Chunk: (at 1,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-256,67,55), Chunk: (at 0,4,7 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-257,67,55), Chunk: (at 15,4,7 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-258,67,55), Chunk: (at 14,4,7 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-258,66,55), Chunk: (at 14,4,7 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-257,66,55), Chunk: (at 15,4,7 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-257,65,55), Chunk: (at 15,4,7 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-257,65,56), Chunk: (at 15,4,8 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-257,66,56), Chunk: (at 15,4,8 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-258,66,56), Chunk: (at 14,4,8 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-258,67,56), Chunk: (at 14,4,8 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-257,67,56), Chunk: (at 15,4,8 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-256,67,56), Chunk: (at 0,4,8 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-255,67,56), Chunk: (at 1,4,8 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-255,66,56), Chunk: (at 1,4,8 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-254,66,56), Chunk: (at 2,4,8 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-253,66,56), Chunk: (at 3,4,8 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-252,66,56), Chunk: (at 4,4,8 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-252,66,57), Chunk: (at 4,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-251,66,57), Chunk: (at 5,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-250,66,57), Chunk: (at 6,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-249,66,57), Chunk: (at 7,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-248,66,57), Chunk: (at 8,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-247,66,57), Chunk: (at 9,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-246,66,57), Chunk: (at 10,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-245,66,57), Chunk: (at 11,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-244,66,57), Chunk: (at 12,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-243,66,57), Chunk: (at 13,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-242,66,57), Chunk: (at 14,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-241,66,57), Chunk: (at 15,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-240,66,57), Chunk: (at 0,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-239,66,57), Chunk: (at 1,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-238,66,57), Chunk: (at 2,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-237,66,57), Chunk: (at 3,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-236,66,57), Chunk: (at 4,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-235,66,57), Chunk: (at 5,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-234,66,57), Chunk: (at 6,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-233,66,57), Chunk: (at 7,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-232,66,57), Chunk: (at 8,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-231,66,57), Chunk: (at 9,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-230,66,57), Chunk: (at 10,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-229,66,57), Chunk: (at 11,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-228,66,57), Chunk: (at 12,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-227,66,57), Chunk: (at 13,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-226,66,57), Chunk: (at 14,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-225,66,57), Chunk: (at 15,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-224,66,57), Chunk: (at 0,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-223,66,57), Chunk: (at 1,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-222,66,57), Chunk: (at 2,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-221,66,57), Chunk: (at 3,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-220,66,57), Chunk: (at 4,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-219,66,57), Chunk: (at 5,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-218,66,57), Chunk: (at 6,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-217,66,57), Chunk: (at 7,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-216,66,57), Chunk: (at 8,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-215,66,57), Chunk: (at 9,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-214,66,57), Chunk: (at 10,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-213,66,57), Chunk: (at 11,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-212,66,57), Chunk: (at 12,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-211,66,57), Chunk: (at 13,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-210,66,57), Chunk: (at 14,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-210,67,57), Chunk: (at 14,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-211,67,57), Chunk: (at 13,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-212,67,57), Chunk: (at 12,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-213,67,57), Chunk: (at 11,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-214,67,57), Chunk: (at 10,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-215,67,57), Chunk: (at 9,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-216,67,57), Chunk: (at 8,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-217,67,57), Chunk: (at 7,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-218,67,57), Chunk: (at 6,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-219,67,57), Chunk: (at 5,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-220,67,57), Chunk: (at 4,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-221,67,57), Chunk: (at 3,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-222,67,57), Chunk: (at 2,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-223,67,57), Chunk: (at 1,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-224,67,57), Chunk: (at 0,4,9 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-225,67,57), Chunk: (at 15,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-226,67,57), Chunk: (at 14,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-227,67,57), Chunk: (at 13,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-228,67,57), Chunk: (at 12,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-229,67,57), Chunk: (at 11,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-230,67,57), Chunk: (at 10,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-231,67,57), Chunk: (at 9,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-232,67,57), Chunk: (at 8,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-233,67,57), Chunk: (at 7,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-234,67,57), Chunk: (at 6,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-235,67,57), Chunk: (at 5,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-236,67,57), Chunk: (at 4,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-237,67,57), Chunk: (at 3,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-238,67,57), Chunk: (at 2,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-239,67,57), Chunk: (at 1,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-240,67,57), Chunk: (at 0,4,9 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-241,67,57), Chunk: (at 15,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-242,67,57), Chunk: (at 14,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-243,67,57), Chunk: (at 13,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-244,67,57), Chunk: (at 12,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-245,67,57), Chunk: (at 11,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-246,67,57), Chunk: (at 10,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-247,67,57), Chunk: (at 9,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-248,67,57), Chunk: (at 8,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-249,67,57), Chunk: (at 7,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-250,67,57), Chunk: (at 6,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-251,67,57), Chunk: (at 5,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-252,67,57), Chunk: (at 4,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-253,67,57), Chunk: (at 3,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-254,67,57), Chunk: (at 2,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-255,67,57), Chunk: (at 1,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-256,67,57), Chunk: (at 0,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-257,67,57), Chunk: (at 15,4,9 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-258,67,57), Chunk: (at 14,4,9 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-259,67,57), Chunk: (at 13,4,9 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-259,66,57), Chunk: (at 13,4,9 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-258,66,57), Chunk: (at 14,4,9 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-257,66,57), Chunk: (at 15,4,9 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-256,66,57), Chunk: (at 0,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-255,66,57), Chunk: (at 1,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-254,66,57), Chunk: (at 2,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-253,66,57), Chunk: (at 3,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-253,65,57), Chunk: (at 3,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-252,65,57), Chunk: (at 4,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-251,65,57), Chunk: (at 5,4,9 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-251,65,58), Chunk: (at 5,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-250,65,58), Chunk: (at 6,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-249,65,58), Chunk: (at 7,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-248,65,58), Chunk: (at 8,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-247,65,58), Chunk: (at 9,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-246,65,58), Chunk: (at 10,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-245,65,58), Chunk: (at 11,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-244,65,58), Chunk: (at 12,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-243,65,58), Chunk: (at 13,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-242,65,58), Chunk: (at 14,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-241,65,58), Chunk: (at 15,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-240,65,58), Chunk: (at 0,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-239,65,58), Chunk: (at 1,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-238,65,58), Chunk: (at 2,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-237,65,58), Chunk: (at 3,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-236,65,58), Chunk: (at 4,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-235,65,58), Chunk: (at 5,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-234,65,58), Chunk: (at 6,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-233,65,58), Chunk: (at 7,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-232,65,58), Chunk: (at 8,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-231,65,58), Chunk: (at 9,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-230,65,58), Chunk: (at 10,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-229,65,58), Chunk: (at 11,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-228,65,58), Chunk: (at 12,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-227,65,58), Chunk: (at 13,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-226,65,58), Chunk: (at 14,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-225,65,58), Chunk: (at 15,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-224,65,58), Chunk: (at 0,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-223,65,58), Chunk: (at 1,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-222,65,58), Chunk: (at 2,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-221,65,58), Chunk: (at 3,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-220,65,58), Chunk: (at 4,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-219,65,58), Chunk: (at 5,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-218,65,58), Chunk: (at 6,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-217,65,58), Chunk: (at 7,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-216,65,58), Chunk: (at 8,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-215,65,58), Chunk: (at 9,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-214,65,58), Chunk: (at 10,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-213,65,58), Chunk: (at 11,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-212,65,58), Chunk: (at 12,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-211,65,58), Chunk: (at 13,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-210,65,58), Chunk: (at 14,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-209,65,58), Chunk: (at 15,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-208,65,58), Chunk: (at 0,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-207,65,58), Chunk: (at 1,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-206,65,58), Chunk: (at 2,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-205,65,58), Chunk: (at 3,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-204,65,58), Chunk: (at 4,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-203,65,58), Chunk: (at 5,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-202,65,58), Chunk: (at 6,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-201,65,58), Chunk: (at 7,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-200,65,58), Chunk: (at 8,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-199,65,58), Chunk: (at 9,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-198,65,58), Chunk: (at 10,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-197,65,58), Chunk: (at 11,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-196,65,58), Chunk: (at 12,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-195,65,58), Chunk: (at 13,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-194,65,58), Chunk: (at 14,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-193,65,58), Chunk: (at 15,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-192,65,58), Chunk: (at 0,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-191,65,58), Chunk: (at 1,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-190,65,58), Chunk: (at 2,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-189,65,58), Chunk: (at 3,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-188,65,58), Chunk: (at 4,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-187,65,58), Chunk: (at 5,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-186,65,58), Chunk: (at 6,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-185,65,58), Chunk: (at 7,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-184,65,58), Chunk: (at 8,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-183,65,58), Chunk: (at 9,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-182,65,58), Chunk: (at 10,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-181,65,58), Chunk: (at 11,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-180,65,58), Chunk: (at 12,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-179,65,58), Chunk: (at 13,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-179,66,58), Chunk: (at 13,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-180,66,58), Chunk: (at 12,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-181,66,58), Chunk: (at 11,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-182,66,58), Chunk: (at 10,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-183,66,58), Chunk: (at 9,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-184,66,58), Chunk: (at 8,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-185,66,58), Chunk: (at 7,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-186,66,58), Chunk: (at 6,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-187,66,58), Chunk: (at 5,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-188,66,58), Chunk: (at 4,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-189,66,58), Chunk: (at 3,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-190,66,58), Chunk: (at 2,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-191,66,58), Chunk: (at 1,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-192,66,58), Chunk: (at 0,4,10 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-193,66,58), Chunk: (at 15,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-194,66,58), Chunk: (at 14,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-195,66,58), Chunk: (at 13,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-196,66,58), Chunk: (at 12,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-197,66,58), Chunk: (at 11,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-198,66,58), Chunk: (at 10,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-199,66,58), Chunk: (at 9,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-200,66,58), Chunk: (at 8,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-201,66,58), Chunk: (at 7,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-202,66,58), Chunk: (at 6,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-203,66,58), Chunk: (at 5,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-204,66,58), Chunk: (at 4,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-205,66,58), Chunk: (at 3,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-206,66,58), Chunk: (at 2,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-207,66,58), Chunk: (at 1,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-208,66,58), Chunk: (at 0,4,10 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-209,66,58), Chunk: (at 15,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-210,66,58), Chunk: (at 14,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-211,66,58), Chunk: (at 13,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-212,66,58), Chunk: (at 12,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-213,66,58), Chunk: (at 11,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-214,66,58), Chunk: (at 10,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-215,66,58), Chunk: (at 9,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-216,66,58), Chunk: (at 8,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-217,66,58), Chunk: (at 7,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-218,66,58), Chunk: (at 6,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-219,66,58), Chunk: (at 5,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-220,66,58), Chunk: (at 4,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-221,66,58), Chunk: (at 3,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-222,66,58), Chunk: (at 2,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-223,66,58), Chunk: (at 1,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-224,66,58), Chunk: (at 0,4,10 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-225,66,58), Chunk: (at 15,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-226,66,58), Chunk: (at 14,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-227,66,58), Chunk: (at 13,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-228,66,58), Chunk: (at 12,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-229,66,58), Chunk: (at 11,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-230,66,58), Chunk: (at 10,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-231,66,58), Chunk: (at 9,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-232,66,58), Chunk: (at 8,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-233,66,58), Chunk: (at 7,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-234,66,58), Chunk: (at 6,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-235,66,58), Chunk: (at 5,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-236,66,58), Chunk: (at 4,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-237,66,58), Chunk: (at 3,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-238,66,58), Chunk: (at 2,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-239,66,58), Chunk: (at 1,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-240,66,58), Chunk: (at 0,4,10 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-241,66,58), Chunk: (at 15,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-242,66,58), Chunk: (at 14,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-243,66,58), Chunk: (at 13,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-244,66,58), Chunk: (at 12,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-245,66,58), Chunk: (at 11,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-246,66,58), Chunk: (at 10,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-247,66,58), Chunk: (at 9,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-248,66,58), Chunk: (at 8,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-249,66,58), Chunk: (at 7,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-250,66,58), Chunk: (at 6,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-251,66,58), Chunk: (at 5,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-252,66,58), Chunk: (at 4,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-253,66,58), Chunk: (at 3,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-254,66,58), Chunk: (at 2,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-255,66,58), Chunk: (at 1,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-256,66,58), Chunk: (at 0,4,10 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-257,66,58), Chunk: (at 15,4,10 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-258,66,58), Chunk: (at 14,4,10 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-259,66,58), Chunk: (at 13,4,10 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-260,66,58), Chunk: (at 12,4,10 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-261,66,58), Chunk: (at 11,4,10 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-262,66,58), Chunk: (at 10,4,10 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-263,66,58), Chunk: (at 9,4,10 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-264,66,58), Chunk: (at 8,4,10 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-265,66,58), Chunk: (at 7,4,10 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-266,66,58), Chunk: (at 6,4,10 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-267,66,58), Chunk: (at 5,4,10 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-268,66,58), Chunk: (at 4,4,10 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-269,66,58), Chunk: (at 3,4,10 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-270,66,58), Chunk: (at 2,4,10 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-271,66,58), Chunk: (at 1,4,10 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-272,66,58), Chunk: (at 0,4,10 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-273,66,58), Chunk: (at 15,4,10 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-274,66,58), Chunk: (at 14,4,10 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-275,66,58), Chunk: (at 13,4,10 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-276,66,58), Chunk: (at 12,4,10 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-277,66,58), Chunk: (at 11,4,10 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-278,66,58), Chunk: (at 10,4,10 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-279,66,58), Chunk: (at 9,4,10 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-280,66,58), Chunk: (at 8,4,10 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-281,66,58), Chunk: (at 7,4,10 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-282,66,58), Chunk: (at 6,4,10 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-283,66,58), Chunk: (at 5,4,10 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-284,66,58), Chunk: (at 4,4,10 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-285,66,58), Chunk: (at 3,4,10 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-286,66,58), Chunk: (at 2,4,10 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-287,66,58), Chunk: (at 1,4,10 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-288,66,58), Chunk: (at 0,4,10 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-289,66,58), Chunk: (at 15,4,10 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-290,66,58), Chunk: (at 14,4,10 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-291,66,58), Chunk: (at 13,4,10 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-292,66,58), Chunk: (at 12,4,10 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-293,66,58), Chunk: (at 11,4,10 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-294,66,58), Chunk: (at 10,4,10 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-295,66,58), Chunk: (at 9,4,10 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-296,66,58), Chunk: (at 8,4,10 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-297,66,58), Chunk: (at 7,4,10 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-298,66,58), Chunk: (at 6,4,10 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-299,66,58), Chunk: (at 5,4,10 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-300,66,58), Chunk: (at 4,4,10 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-301,66,58), Chunk: (at 3,4,10 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-302,66,58), Chunk: (at 2,4,10 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-303,66,58), Chunk: (at 1,4,10 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-304,66,58), Chunk: (at 0,4,10 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-305,66,58), Chunk: (at 15,4,10 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-306,66,58), Chunk: (at 14,4,10 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-307,66,58), Chunk: (at 13,4,10 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-308,66,58), Chunk: (at 12,4,10 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-309,66,58), Chunk: (at 11,4,10 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-310,66,58), Chunk: (at 10,4,10 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-311,66,58), Chunk: (at 9,4,10 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-312,66,58), Chunk: (at 8,4,10 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-313,66,58), Chunk: (at 7,4,10 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-314,66,58), Chunk: (at 6,4,10 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-315,66,58), Chunk: (at 5,4,10 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-316,66,58), Chunk: (at 4,4,10 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-317,66,58), Chunk: (at 3,4,10 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-318,66,58), Chunk: (at 2,4,10 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-319,66,58), Chunk: (at 1,4,10 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-320,66,58), Chunk: (at 0,4,10 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-321,66,58), Chunk: (at 15,4,10 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-322,66,58), Chunk: (at 14,4,10 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-323,66,58), Chunk: (at 13,4,10 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-324,66,58), Chunk: (at 12,4,10 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-325,66,58), Chunk: (at 11,4,10 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-326,66,58), Chunk: (at 10,4,10 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-327,66,58), Chunk: (at 9,4,10 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-328,66,58), Chunk: (at 8,4,10 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-329,66,58), Chunk: (at 7,4,10 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-330,66,58), Chunk: (at 6,4,10 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-331,66,58), Chunk: (at 5,4,10 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-332,66,58), Chunk: (at 4,4,10 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-333,66,58), Chunk: (at 3,4,10 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-334,66,58), Chunk: (at 2,4,10 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-335,66,58), Chunk: (at 1,4,10 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-336,66,58), Chunk: (at 0,4,10 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-336,66,59), Chunk: (at 0,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-335,66,59), Chunk: (at 1,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-334,66,59), Chunk: (at 2,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-333,66,59), Chunk: (at 3,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-332,66,59), Chunk: (at 4,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-331,66,59), Chunk: (at 5,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-330,66,59), Chunk: (at 6,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-329,66,59), Chunk: (at 7,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-328,66,59), Chunk: (at 8,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-327,66,59), Chunk: (at 9,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-326,66,59), Chunk: (at 10,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-325,66,59), Chunk: (at 11,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-324,66,59), Chunk: (at 12,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-323,66,59), Chunk: (at 13,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-322,66,59), Chunk: (at 14,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-321,66,59), Chunk: (at 15,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-320,66,59), Chunk: (at 0,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-319,66,59), Chunk: (at 1,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-318,66,59), Chunk: (at 2,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-317,66,59), Chunk: (at 3,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-316,66,59), Chunk: (at 4,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-315,66,59), Chunk: (at 5,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-314,66,59), Chunk: (at 6,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-313,66,59), Chunk: (at 7,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-312,66,59), Chunk: (at 8,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-311,66,59), Chunk: (at 9,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-310,66,59), Chunk: (at 10,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-309,66,59), Chunk: (at 11,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-308,66,59), Chunk: (at 12,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-307,66,59), Chunk: (at 13,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-306,66,59), Chunk: (at 14,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-305,66,59), Chunk: (at 15,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-305,65,59), Chunk: (at 15,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-306,65,59), Chunk: (at 14,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-307,65,59), Chunk: (at 13,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-308,65,59), Chunk: (at 12,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-309,65,59), Chunk: (at 11,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-310,65,59), Chunk: (at 10,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-311,65,59), Chunk: (at 9,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-312,65,59), Chunk: (at 8,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-313,65,59), Chunk: (at 7,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-314,65,59), Chunk: (at 6,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-315,65,59), Chunk: (at 5,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-316,65,59), Chunk: (at 4,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-317,65,59), Chunk: (at 3,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-318,65,59), Chunk: (at 2,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-319,65,59), Chunk: (at 1,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-320,65,59), Chunk: (at 0,4,11 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-321,65,59), Chunk: (at 15,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-322,65,59), Chunk: (at 14,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-323,65,59), Chunk: (at 13,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-324,65,59), Chunk: (at 12,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-325,65,59), Chunk: (at 11,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-326,65,59), Chunk: (at 10,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-327,65,59), Chunk: (at 9,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-328,65,59), Chunk: (at 8,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-329,65,59), Chunk: (at 7,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-330,65,59), Chunk: (at 6,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-331,65,59), Chunk: (at 5,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-332,65,59), Chunk: (at 4,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-333,65,59), Chunk: (at 3,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-334,65,59), Chunk: (at 2,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-335,65,59), Chunk: (at 1,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-336,65,59), Chunk: (at 0,4,11 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-337,65,59), Chunk: (at 15,4,11 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-338,65,59), Chunk: (at 14,4,11 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-339,65,59), Chunk: (at 13,4,11 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-340,65,59), Chunk: (at 12,4,11 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-341,65,59), Chunk: (at 11,4,11 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-342,65,59), Chunk: (at 10,4,11 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-343,65,59), Chunk: (at 9,4,11 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-344,65,59), Chunk: (at 8,4,11 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-345,65,59), Chunk: (at 7,4,11 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-346,65,59), Chunk: (at 6,4,11 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-347,65,59), Chunk: (at 5,4,11 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-348,65,59), Chunk: (at 4,4,11 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-348,65,60), Chunk: (at 4,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-347,65,60), Chunk: (at 5,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-346,65,60), Chunk: (at 6,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-345,65,60), Chunk: (at 7,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-344,65,60), Chunk: (at 8,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-343,65,60), Chunk: (at 9,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-342,65,60), Chunk: (at 10,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-342,66,60), Chunk: (at 10,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-343,66,60), Chunk: (at 9,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-344,66,60), Chunk: (at 8,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-345,66,60), Chunk: (at 7,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-346,66,60), Chunk: (at 6,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-347,66,60), Chunk: (at 5,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-348,66,60), Chunk: (at 4,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-349,66,60), Chunk: (at 3,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-350,66,60), Chunk: (at 2,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-351,66,60), Chunk: (at 1,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-352,66,60), Chunk: (at 0,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-353,66,60), Chunk: (at 15,4,12 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-354,66,60), Chunk: (at 14,4,12 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-355,66,60), Chunk: (at 13,4,12 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-356,66,60), Chunk: (at 12,4,12 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-357,66,60), Chunk: (at 11,4,12 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-357,66,59), Chunk: (at 11,4,11 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-356,66,59), Chunk: (at 12,4,11 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-355,66,59), Chunk: (at 13,4,11 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-354,66,59), Chunk: (at 14,4,11 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-353,66,59), Chunk: (at 15,4,11 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-352,66,59), Chunk: (at 0,4,11 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-351,66,59), Chunk: (at 1,4,11 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-350,66,59), Chunk: (at 2,4,11 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-350,65,59), Chunk: (at 2,4,11 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-351,65,59), Chunk: (at 1,4,11 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-352,65,59), Chunk: (at 0,4,11 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-353,65,59), Chunk: (at 15,4,11 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-354,65,59), Chunk: (at 14,4,11 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-355,65,59), Chunk: (at 13,4,11 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-356,65,59), Chunk: (at 12,4,11 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-357,65,59), Chunk: (at 11,4,11 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-357,64,59), Chunk: (at 11,4,11 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-357,64,60), Chunk: (at 11,4,12 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-358,64,60), Chunk: (at 10,4,12 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-358,65,60), Chunk: (at 10,4,12 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-357,65,60), Chunk: (at 11,4,12 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-356,65,60), Chunk: (at 12,4,12 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-355,65,60), Chunk: (at 13,4,12 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-354,65,60), Chunk: (at 14,4,12 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-353,65,60), Chunk: (at 15,4,12 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-352,65,60), Chunk: (at 0,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-351,65,60), Chunk: (at 1,4,12 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-351,65,61), Chunk: (at 1,4,13 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-352,65,61), Chunk: (at 0,4,13 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-353,65,61), Chunk: (at 15,4,13 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-354,65,61), Chunk: (at 14,4,13 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-355,65,61), Chunk: (at 13,4,13 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-356,65,61), Chunk: (at 12,4,13 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-357,65,61), Chunk: (at 11,4,13 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-357,66,61), Chunk: (at 11,4,13 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-356,66,61), Chunk: (at 12,4,13 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-355,66,61), Chunk: (at 13,4,13 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-354,66,61), Chunk: (at 14,4,13 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-353,66,61), Chunk: (at 15,4,13 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-352,66,61), Chunk: (at 0,4,13 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-351,66,61), Chunk: (at 1,4,13 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-350,66,61), Chunk: (at 2,4,13 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-349,66,61), Chunk: (at 3,4,13 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-348,66,61), Chunk: (at 4,4,13 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-347,66,61), Chunk: (at 5,4,13 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-346,66,61), Chunk: (at 6,4,13 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-346,65,61), Chunk: (at 6,4,13 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-345,65,61), Chunk: (at 7,4,13 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-344,65,61), Chunk: (at 8,4,13 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-343,65,61), Chunk: (at 9,4,13 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-343,65,62), Chunk: (at 9,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-342,65,62), Chunk: (at 10,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-341,65,62), Chunk: (at 11,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-340,65,62), Chunk: (at 12,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-339,65,62), Chunk: (at 13,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-338,65,62), Chunk: (at 14,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-337,65,62), Chunk: (at 15,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-336,65,62), Chunk: (at 0,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-335,65,62), Chunk: (at 1,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-334,65,62), Chunk: (at 2,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-333,65,62), Chunk: (at 3,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-332,65,62), Chunk: (at 4,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-331,65,62), Chunk: (at 5,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-330,65,62), Chunk: (at 6,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-329,65,62), Chunk: (at 7,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-328,65,62), Chunk: (at 8,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-327,65,62), Chunk: (at 9,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-326,65,62), Chunk: (at 10,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-325,65,62), Chunk: (at 11,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-325,66,62), Chunk: (at 11,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-326,66,62), Chunk: (at 10,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-327,66,62), Chunk: (at 9,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-328,66,62), Chunk: (at 8,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-329,66,62), Chunk: (at 7,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-330,66,62), Chunk: (at 6,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-331,66,62), Chunk: (at 5,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-332,66,62), Chunk: (at 4,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-333,66,62), Chunk: (at 3,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-334,66,62), Chunk: (at 2,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-335,66,62), Chunk: (at 1,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-336,66,62), Chunk: (at 0,4,14 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-337,66,62), Chunk: (at 15,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-338,66,62), Chunk: (at 14,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-339,66,62), Chunk: (at 13,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-340,66,62), Chunk: (at 12,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-341,66,62), Chunk: (at 11,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-342,66,62), Chunk: (at 10,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-343,66,62), Chunk: (at 9,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-344,66,62), Chunk: (at 8,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-345,66,62), Chunk: (at 7,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-346,66,62), Chunk: (at 6,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-347,66,62), Chunk: (at 5,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-348,66,62), Chunk: (at 4,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-349,66,62), Chunk: (at 3,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-350,66,62), Chunk: (at 2,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-351,66,62), Chunk: (at 1,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-352,66,62), Chunk: (at 0,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-353,66,62), Chunk: (at 15,4,14 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-354,66,62), Chunk: (at 14,4,14 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-355,66,62), Chunk: (at 13,4,14 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-356,66,62), Chunk: (at 12,4,14 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-356,65,62), Chunk: (at 12,4,14 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-355,65,62), Chunk: (at 13,4,14 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-354,65,62), Chunk: (at 14,4,14 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-353,65,62), Chunk: (at 15,4,14 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-352,65,62), Chunk: (at 0,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-351,65,62), Chunk: (at 1,4,14 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-351,65,63), Chunk: (at 1,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-352,65,63), Chunk: (at 0,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-353,65,63), Chunk: (at 15,4,15 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-354,65,63), Chunk: (at 14,4,15 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-355,65,63), Chunk: (at 13,4,15 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-356,65,63), Chunk: (at 12,4,15 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-356,66,63), Chunk: (at 12,4,15 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-355,66,63), Chunk: (at 13,4,15 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-354,66,63), Chunk: (at 14,4,15 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-353,66,63), Chunk: (at 15,4,15 in -23,3; contains blocks -368,0,48 to -353,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-352,66,63), Chunk: (at 0,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-351,66,63), Chunk: (at 1,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-350,66,63), Chunk: (at 2,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-349,66,63), Chunk: (at 3,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-348,66,63), Chunk: (at 4,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-347,66,63), Chunk: (at 5,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-346,66,63), Chunk: (at 6,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-345,66,63), Chunk: (at 7,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-344,66,63), Chunk: (at 8,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-343,66,63), Chunk: (at 9,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-343,65,63), Chunk: (at 9,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-342,65,63), Chunk: (at 10,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-341,65,63), Chunk: (at 11,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-340,65,63), Chunk: (at 12,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-339,65,63), Chunk: (at 13,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-338,65,63), Chunk: (at 14,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-337,65,63), Chunk: (at 15,4,15 in -22,3; contains blocks -352,0,48 to -337,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-336,65,63), Chunk: (at 0,4,15 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-335,65,63), Chunk: (at 1,4,15 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-334,65,63), Chunk: (at 2,4,15 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-333,65,63), Chunk: (at 3,4,15 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-332,65,63), Chunk: (at 4,4,15 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-331,65,63), Chunk: (at 5,4,15 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-330,65,63), Chunk: (at 6,4,15 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-329,65,63), Chunk: (at 7,4,15 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-328,65,63), Chunk: (at 8,4,15 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-327,65,63), Chunk: (at 9,4,15 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-326,65,63), Chunk: (at 10,4,15 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-325,65,63), Chunk: (at 11,4,15 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-324,65,63), Chunk: (at 12,4,15 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-323,65,63), Chunk: (at 13,4,15 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-322,65,63), Chunk: (at 14,4,15 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-321,65,63), Chunk: (at 15,4,15 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-321,66,63), Chunk: (at 15,4,15 in -21,3; contains blocks -336,0,48 to -321,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-320,66,63), Chunk: (at 0,4,15 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-319,66,63), Chunk: (at 1,4,15 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-318,66,63), Chunk: (at 2,4,15 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-317,66,63), Chunk: (at 3,4,15 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-316,66,63), Chunk: (at 4,4,15 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-315,66,63), Chunk: (at 5,4,15 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-314,66,63), Chunk: (at 6,4,15 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-313,66,63), Chunk: (at 7,4,15 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-312,66,63), Chunk: (at 8,4,15 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-311,66,63), Chunk: (at 9,4,15 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-310,66,63), Chunk: (at 10,4,15 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-309,66,63), Chunk: (at 11,4,15 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-308,66,63), Chunk: (at 12,4,15 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-307,66,63), Chunk: (at 13,4,15 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-306,66,63), Chunk: (at 14,4,15 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-305,66,63), Chunk: (at 15,4,15 in -20,3; contains blocks -320,0,48 to -305,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-304,66,63), Chunk: (at 0,4,15 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-303,66,63), Chunk: (at 1,4,15 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-302,66,63), Chunk: (at 2,4,15 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-301,66,63), Chunk: (at 3,4,15 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-300,66,63), Chunk: (at 4,4,15 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-299,66,63), Chunk: (at 5,4,15 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-298,66,63), Chunk: (at 6,4,15 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-297,66,63), Chunk: (at 7,4,15 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-296,66,63), Chunk: (at 8,4,15 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-295,66,63), Chunk: (at 9,4,15 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-294,66,63), Chunk: (at 10,4,15 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-293,66,63), Chunk: (at 11,4,15 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-292,66,63), Chunk: (at 12,4,15 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-291,66,63), Chunk: (at 13,4,15 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-290,66,63), Chunk: (at 14,4,15 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-289,66,63), Chunk: (at 15,4,15 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-289,67,63), Chunk: (at 15,4,15 in -19,3; contains blocks -304,0,48 to -289,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-288,67,63), Chunk: (at 0,4,15 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-287,67,63), Chunk: (at 1,4,15 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-286,67,63), Chunk: (at 2,4,15 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-285,67,63), Chunk: (at 3,4,15 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-284,67,63), Chunk: (at 4,4,15 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-283,67,63), Chunk: (at 5,4,15 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-282,67,63), Chunk: (at 6,4,15 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-281,67,63), Chunk: (at 7,4,15 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-280,67,63), Chunk: (at 8,4,15 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-279,67,63), Chunk: (at 9,4,15 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-278,67,63), Chunk: (at 10,4,15 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-277,67,63), Chunk: (at 11,4,15 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-276,67,63), Chunk: (at 12,4,15 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-275,67,63), Chunk: (at 13,4,15 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-274,67,63), Chunk: (at 14,4,15 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-273,67,63), Chunk: (at 15,4,15 in -18,3; contains blocks -288,0,48 to -273,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-272,67,63), Chunk: (at 0,4,15 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-271,67,63), Chunk: (at 1,4,15 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-270,67,63), Chunk: (at 2,4,15 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-269,67,63), Chunk: (at 3,4,15 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-268,67,63), Chunk: (at 4,4,15 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-267,67,63), Chunk: (at 5,4,15 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-266,67,63), Chunk: (at 6,4,15 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-265,67,63), Chunk: (at 7,4,15 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-264,67,63), Chunk: (at 8,4,15 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-263,67,63), Chunk: (at 9,4,15 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-262,67,63), Chunk: (at 10,4,15 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-261,67,63), Chunk: (at 11,4,15 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-261,66,63), Chunk: (at 11,4,15 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-260,66,63), Chunk: (at 12,4,15 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-259,66,63), Chunk: (at 13,4,15 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-258,66,63), Chunk: (at 14,4,15 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-257,66,63), Chunk: (at 15,4,15 in -17,3; contains blocks -272,0,48 to -257,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-256,66,63), Chunk: (at 0,4,15 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-255,66,63), Chunk: (at 1,4,15 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-254,66,63), Chunk: (at 2,4,15 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-253,66,63), Chunk: (at 3,4,15 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-252,66,63), Chunk: (at 4,4,15 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-251,66,63), Chunk: (at 5,4,15 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-250,66,63), Chunk: (at 6,4,15 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-249,66,63), Chunk: (at 7,4,15 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-248,66,63), Chunk: (at 8,4,15 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-247,66,63), Chunk: (at 9,4,15 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-246,66,63), Chunk: (at 10,4,15 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-245,66,63), Chunk: (at 11,4,15 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-244,66,63), Chunk: (at 12,4,15 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-243,66,63), Chunk: (at 13,4,15 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-242,66,63), Chunk: (at 14,4,15 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-241,66,63), Chunk: (at 15,4,15 in -16,3; contains blocks -256,0,48 to -241,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-240,66,63), Chunk: (at 0,4,15 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-240,65,63), Chunk: (at 0,4,15 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-239,65,63), Chunk: (at 1,4,15 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-238,65,63), Chunk: (at 2,4,15 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-237,65,63), Chunk: (at 3,4,15 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-236,65,63), Chunk: (at 4,4,15 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-235,65,63), Chunk: (at 5,4,15 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-234,65,63), Chunk: (at 6,4,15 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-233,65,63), Chunk: (at 7,4,15 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-232,65,63), Chunk: (at 8,4,15 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-231,65,63), Chunk: (at 9,4,15 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-230,65,63), Chunk: (at 10,4,15 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-229,65,63), Chunk: (at 11,4,15 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-228,65,63), Chunk: (at 12,4,15 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-227,65,63), Chunk: (at 13,4,15 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-226,65,63), Chunk: (at 14,4,15 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-225,65,63), Chunk: (at 15,4,15 in -15,3; contains blocks -240,0,48 to -225,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-224,65,63), Chunk: (at 0,4,15 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-223,65,63), Chunk: (at 1,4,15 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-222,65,63), Chunk: (at 2,4,15 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-221,65,63), Chunk: (at 3,4,15 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-220,65,63), Chunk: (at 4,4,15 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-219,65,63), Chunk: (at 5,4,15 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-218,65,63), Chunk: (at 6,4,15 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-217,65,63), Chunk: (at 7,4,15 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-216,65,63), Chunk: (at 8,4,15 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-215,65,63), Chunk: (at 9,4,15 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-214,65,63), Chunk: (at 10,4,15 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-213,65,63), Chunk: (at 11,4,15 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-212,65,63), Chunk: (at 12,4,15 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-211,65,63), Chunk: (at 13,4,15 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-210,65,63), Chunk: (at 14,4,15 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-209,65,63), Chunk: (at 15,4,15 in -14,3; contains blocks -224,0,48 to -209,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-208,65,63), Chunk: (at 0,4,15 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-207,65,63), Chunk: (at 1,4,15 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-206,65,63), Chunk: (at 2,4,15 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-205,65,63), Chunk: (at 3,4,15 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-204,65,63), Chunk: (at 4,4,15 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-203,65,63), Chunk: (at 5,4,15 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-202,65,63), Chunk: (at 6,4,15 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-201,65,63), Chunk: (at 7,4,15 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-200,65,63), Chunk: (at 8,4,15 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-199,65,63), Chunk: (at 9,4,15 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-198,65,63), Chunk: (at 10,4,15 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-197,65,63), Chunk: (at 11,4,15 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-196,65,63), Chunk: (at 12,4,15 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-195,65,63), Chunk: (at 13,4,15 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-194,65,63), Chunk: (at 14,4,15 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-193,65,63), Chunk: (at 15,4,15 in -13,3; contains blocks -208,0,48 to -193,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-192,65,63), Chunk: (at 0,4,15 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-191,65,63), Chunk: (at 1,4,15 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-190,65,63), Chunk: (at 2,4,15 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-189,65,63), Chunk: (at 3,4,15 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-188,65,63), Chunk: (at 4,4,15 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-187,65,63), Chunk: (at 5,4,15 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-186,65,63), Chunk: (at 6,4,15 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-185,65,63), Chunk: (at 7,4,15 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-184,65,63), Chunk: (at 8,4,15 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-184,66,63), Chunk: (at 8,4,15 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-183,66,63), Chunk: (at 9,4,15 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-182,66,63), Chunk: (at 10,4,15 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-181,66,63), Chunk: (at 11,4,15 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-180,66,63), Chunk: (at 12,4,15 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-179,66,63), Chunk: (at 13,4,15 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-178,66,63), Chunk: (at 14,4,15 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-177,66,63), Chunk: (at 15,4,15 in -12,3; contains blocks -192,0,48 to -177,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-176,66,63), Chunk: (at 0,4,15 in -11,3; contains blocks -176,0,48 to -161,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-175,66,63), Chunk: (at 1,4,15 in -11,3; contains blocks -176,0,48 to -161,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-174,66,63), Chunk: (at 2,4,15 in -11,3; contains blocks -176,0,48 to -161,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-173,66,63), Chunk: (at 3,4,15 in -11,3; contains blocks -176,0,48 to -161,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-172,66,63), Chunk: (at 4,4,15 in -11,3; contains blocks -176,0,48 to -161,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-171,66,63), Chunk: (at 5,4,15 in -11,3; contains blocks -176,0,48 to -161,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-170,66,63), Chunk: (at 6,4,15 in -11,3; contains blocks -176,0,48 to -161,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-169,66,63), Chunk: (at 7,4,15 in -11,3; contains blocks -176,0,48 to -161,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-168,66,63), Chunk: (at 8,4,15 in -11,3; contains blocks -176,0,48 to -161,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-167,66,63), Chunk: (at 9,4,15 in -11,3; contains blocks -176,0,48 to -161,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-166,66,63), Chunk: (at 10,4,15 in -11,3; contains blocks -176,0,48 to -161,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-165,66,63), Chunk: (at 11,4,15 in -11,3; contains blocks -176,0,48 to -161,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-164,66,63), Chunk: (at 12,4,15 in -11,3; contains blocks -176,0,48 to -161,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- Block being updated --
Details:
	Source block type: ID #64 (tile.doorWood // net.minecraft.block.BlockDoor)
	Block type: ID #255 (tile.blockManaPod // thaumcraft.common.blocks.BlockManaPod)
	Block data value: 0 / 0x0 / 0b0000
	Block location: World: (-163,66,63), Chunk: (at 13,4,15 in -11,3; contains blocks -176,0,48 to -161,255,63), Region: (-1,0; contains chunks -32,0 to -1,31, blocks -512,0,0 to -1,255,511)

-- System Details --
Details:
	Minecraft Version: 1.7.10
	Operating System: Windows 10 (amd64) version 10.0
	Java Version: 1.8.0_25, Oracle Corporation
	Java VM Version: Java HotSpot(TM) 64-Bit Server VM (mixed mode), Oracle Corporation
	Memory: 900093592 bytes (858 MB) / 2360868864 bytes (2251 MB) up to 3817865216 bytes (3641 MB)
	JVM Flags: 4 total; -XX:HeapDumpPath=MojangTricksIntelDriversForPerformance_javaw.exe_minecraft.exe.heapdump -Xmx4096m -Xms256m -XX:PermSize=256m
	AABB Pool Size: 0 (0 bytes; 0 MB) allocated, 0 (0 bytes; 0 MB) used
	IntCache: cache: 0, tcache: 0, allocated: 13, tallocated: 95
	FML: MCP v9.05 FML v7.10.99.99 111 mods loaded, 111 mods active
	States: 'U' = Unloaded 'L' = Loaded 'C' = Constructed 'H' = Pre-initialized 'I' = Initialized 'J' = Post-initialized 'A' = Available 'D' = Disabled 'E' = Errored
	UCHIJAA	mcp{9.05} [Minecraft Coder Pack] (minecraft.jar) 
	UCHIJAA	FML{7.10.99.99} [Forge Mod Loader] (forge-1.7.10-10.13.4.1614-1.7.10.jar) 
	UCHIJAA	Forge{10.13.4.1614} [Minecraft Forge] (forge-1.7.10-10.13.4.1614-1.7.10.jar) 
	UCHIJAA	AM2-Preloader{0.0.3} [AMCore] (minecraft.jar) 
	UCHIJAA	CodeChickenCore{1.0.7.47} [CodeChicken Core] (minecraft.jar) 
	UCHIJAA	NotEnoughItems{1.0.5.120} [Not Enough Items] (NotEnoughItems-1.7.10-1.0.5.120-universal.jar) 
	UCHIJAA	ThaumicTinkerer-preloader{0.1} [Thaumic Tinkerer Core] (minecraft.jar) 
	UCHIJAA	WitchingGadgetsCore{1.1.10} [Witching Gadgets Core] (minecraft.jar) 
	UCHIJAA	FastCraft{1.23} [FastCraft] (fastcraft-1.23.jar) 
	UCHIJAA	battlegear2{1.7.10} [Mine & Blade Battlegear 2 - Bullseye] (1.7.10-MB_Battlegear2-Bullseye-1.0.8.3.jar) 
	UCHIJAA	AnimationAPI{1.2.4} [AnimationAPI] (AnimationAPI-1.7.10-1.2.4.jar) 
	UCHIJAA	arsmagica2{1.4.0.009} [Ars Magica 2] (1.7.10_AM2-1.4.0.009.jar) 
	UCHIJAA	bspkrsCore{6.16} [bspkrsCore] ([1.7.10]bspkrsCore-universal-6.16.jar) 
	UCHIJAA	ArmorStatusHUD{1.28} [ArmorStatusHUD] ([1.7.10]ArmorStatusHUD-client-1.28.jar) 
	UCHIJAA	StatusEffectHUD{1.27} [StatusEffectHUD] ([1.7.10]StatusEffectHUD-client-1.27.jar) 
	UCHIJAA	Treecapitator{1.7.10} [Treecapitator] ([1.7.10]Treecapitator-universal-2.0.4.jar) 
	UCHIJAA	Baubles{1.0.1.10} [Baubles] (Baubles-1.7.10-1.0.1.10.jar) 
	UCHIJAA	adventurebackpack{1.7.10-0.8b} [Adventure Backpack] (adventurebackpack-1.7.10-0.8c.jar) 
	UCHIJAA	AgriCraft{1.7.10-1.5.0} [AgriCraft] (AgriCraft-1.7.10-1.5.0.jar) 
	UCHIJAA	ArchimedesShips{1.7.10 v1.7.1} [Archimedes' Ships] (ArchimedesShips-1.7.1.jar) 
	UCHIJAA	armourersWorkshop{1.7.10-0.42.5} [Armourer's Workshop] (Armourers-Workshop-1.7.10-0.42.5.jar) 
	UCHIJAA	plushieWrapper{0.0.0} [Plushie Wrapper] (Armourers-Workshop-1.7.10-0.42.5.jar) 
	UCHIJAA	Thaumcraft{4.2.3.5} [Thaumcraft] (Thaumcraft-1.7.10-4.2.3.5.jar) 
	UCHIJAA	Waila{1.5.10} [Waila] (Waila-1.5.10_1.7.10.jar) 
	UCHIJAA	Automagy{0.28.2} [Automagy] (Automagy-1.7.10-0.28.2.jar) 
	UCHIJAA	baublelicious{1.7.10-1.2.2-final} [Baublelicious] (baublelicious-1.7.10-1.2.2-final.jar) 
	UCHIJAA	baublesstuff{2.1.2} [Baubles Stuff] (baublesstuff-2.1.2.jar) 
	UCHIJAA	betterbuilderswands{0.8.1} [Better Builder's Wands] (BetterBuildersWands-0.8.1-1.7.10r92+aec06c3.jar) 
	UCHIJAA	BiblioCraft{1.11.5} [BiblioCraft] (BiblioCraft[v1.11.5][MC1.7.10].jar) 
	UCHIJAA	BiomesOPlenty{2.1.0} [Biomes O' Plenty] (BiomesOPlenty-1.7.10-2.1.0.2027-universal.jar) 
	UCHIJAA	Botania{r1.8-249} [Botania] (Botania r1.8-249.jar) 
	UCHIJAA	shadowfox_botany{0.1.20} [Botanical Addons] (BotanicalAddons-r0.1.20-1.jar) 
	UCHIJAA	EE3{0.3.0.547} [Equivalent Exchange 3] (EquivalentExchange3-1.7.10-0.3.0.547.jar) 
	UCHIJAA	ForgeMultipart{1.2.0.345} [Forge Multipart] (ForgeMultipart-1.7.10-1.2.0.345-universal.jar) 
	UCHIJAA	chisel{2.9.5.11} [Chisel] (Chisel-2.9.5.11.jar) 
	UCHIJAA	CarpentersBlocks{3.3.8.1} [Carpenter's Blocks] (Carpenter's Blocks v3.3.8.1 - MC 1.7.10.jar) 
	UCHIJAA	ChickenChunks{1.3.4.19} [ChickenChunks] (ChickenChunks-1.7.10-1.3.4.19-universal.jar) 
	UCHIJAA	cookiecore{1.4.0} [Cookie Core] (CookieCore-1.7.10-1.4.0-11.jar) 
	UCHIJAA	creativecore{1.3.14} [CreativeCore] (CreativeCore v1.3.24 mc1.7.10.jar) 
	UCHIJAA	CustomMainMenu{1.9.2} [Custom Main Menu] (CustomMainMenu-MC1.7.10-1.9.2.jar) 
	UCHIJAA	customnpcs{1.7.10d} [CustomNpcs] (CustomNPCs_1.7.10d(21feb16).jar) 
	UCHIJAA	DamageIndicatorsMod{3.2.3} [Damage Indicators] (DamageIndicatorsMod-3.2.3.jar) 
	UCHIJAA	defaultkeys{1.0.28} [Default Keyconfig] (defaultkeys-mc1.7.10-1.0.28.jar) 
	UCHIJAA	DynamicLights{1.3.9a} [Dynamic Lights] (Dynamic Lights-1.3.9a-MC1.7.10.jar) 
	UCHIJAA	LatCoreMC{1.6.11} [LatCoreMC] (LatCoreMC-1.7.10-1.6.11.1.jar) 
	UCHIJAA	EMC_Condenser{1.6.11} [EMC Condenser Mod] (EMC_Condenser-1.7.10-1.6.11.1.jar) 
	UCHIJAA	EnderStorage{1.4.7.37} [EnderStorage] (EnderStorage-1.7.10-1.4.7.37-universal.jar) 
	UCHIJAA	MetallurgyCore{4.0.5} [Metallurgy Core] (MetallurgyCore-1.7.10-4.0.5.30.jar) 
	UCHIJAA	Mantle{1.7.10-0.3.2.jenkins191} [Mantle] (Mantle-1.7.10-0.3.2b.jar) 
	UCHIJAA	TConstruct{1.7.10-1.8.8.build988} [Tinkers' Construct] (TConstruct-1.7.10-1.8.8.jar) 
	UCHIJAA	Metallurgy{4.0.9} [Metallurgy 4] (Metallurgy-1.7.10-4.0.9.148.jar) 
	UCHIJAA	harvestcraft{1.7.10j} [Pam's HarvestCraft] (Pam's HarvestCraft 1.7.10Lb.jar) 
	UCHIJAA	MineTweaker3{3.0.10} [MineTweaker 3] (MineTweaker3-1.7.10-3.0.10B.jar) 
	UCHIJAA	TSteelworks{1.7.10-1.1.2} [Tinkers' Steelworks] (TSteelworks-1.7.10-1.1.2-20.jar) 
	UCHIJAA	ExtraTiC{1.4.6} [ExtraTiC] (ExtraTiC-1.7.10-1.4.6.jar) 
	UCHIJAA	fastleafdecay{1.4} [Fast Leaf Decay] (FastLeafDecay-1.7.10-1.4.jar) 
	UCHIJAA	ThaumicTinkerer{unspecified} [Thaumic Tinkerer] (ThaumicTinkerer-2.5-1.7.10-164.jar) 
	UCHIJAA	ForbiddenMagic{1.7.10-0.575} [Forbidden Magic] (Forbidden Magic-1.7.10-0.575.jar) 
	UCHIJAA	FTBL{1.0.18.2} [FTBLib] (FTBLib-1.7.10-1.0.18.3.jar) 
	UCHIJAA	FTBU{1.0.18.2} [FTBUtilities] (FTBUtilities-1.7.10-1.0.18.3.jar) 
	UCHIJAA	GraveStone{2.16.1} [GraveStone] (GraveStone-2.16.1.jar) 
	UCHIJAA	headcrumbs{1.7.4} [Headcrumbs] (Headcrumbs-1.7.4.jar) 
	UCHIJAA	HopperDuctMod{1.3.2} [Hopper Ducts] (hopperductmod-1.7.10-1.3.2.jar) 
	UCHIJAA	inventorytweaks{1.59-dev-152-cf6e263} [Inventory Tweaks] (InventoryTweaks-1.59-dev-152.jar) 
	UCHIJAA	IronChest{6.0.60.741} [Iron Chest] (ironchest-1.7.10-6.0.60.741-universal.jar) 
	UCHIJAA	JABBA{1.2.2} [JABBA] (Jabba-1.2.2_1.7.10.jar) 
	UCHIJAA	neilotr{0.4.2} [NEI Addon for the "The Lord of the Rings" Minecraft Mod] (Lord Of The Rings Mod - NEI Plugin.jar) 
	UCHIJAA	lotr{Beta v30.5 for Minecraft 1.7.10} [The Lord of the Rings Mod] (Lord of the Rings Mod.jar) 
	UCHIJAA	MapWriter{2.1.8} [MapWriter] (MapWriter-1.7.10-2.1.10.jar) 
	UCHIJAA	metallurgychisel{1.0.0.11} [Metallurgy Chisel] (MetallurgyChisel-1.7.10-1.0.0.11.jar) 
	UCHIJAA	mythril{1.6} [Mythril mod] (mithril_mod-1.7.2-1.6.jar) 
	UCHIJAA	MobProperties{1.0.2} [Mob Properties] (MobProperties-1.7.10-1.0.2.jar) 
	UCHIJAA	modtweaker2{0.9.6} [Mod Tweaker 2] (ModTweaker2-0.9.6.jar) 
	UCHIJAA	AS_MultiMine{1.4.3} [Multi Mine] (MultiMine-1.7.10.jar) 
	UCHIJAA	NEIAddons{1.12.14.40} [NEI Addons] (neiaddons-1.12.14.40-mc1.7.10.jar) 
	UCHIJAA	NEIAddons|Developer{1.12.14.40} [NEI Addons: Developer Tools] (neiaddons-1.12.14.40-mc1.7.10.jar) 
	UCHIJAA	NEIAddons|AppEng{1.12.14.40} [NEI Addons: Applied Energistics 2] (neiaddons-1.12.14.40-mc1.7.10.jar) 
	UCHIJAA	NEIAddons|Botany{1.12.14.40} [NEI Addons: Botany] (neiaddons-1.12.14.40-mc1.7.10.jar) 
	UCHIJAA	NEIAddons|Forestry{1.12.14.40} [NEI Addons: Forestry] (neiaddons-1.12.14.40-mc1.7.10.jar) 
	UCHIJAA	NEIAddons|CraftingTables{1.12.14.40} [NEI Addons: Crafting Tables] (neiaddons-1.12.14.40-mc1.7.10.jar) 
	UCHIJAA	NEIAddons|ExNihilo{1.12.14.40} [NEI Addons: Ex Nihilo] (neiaddons-1.12.14.40-mc1.7.10.jar) 
	UCHIJAA	recipehandler{1.7.10} [NoMoreRecipeConflict] (NoMoreRecipeConflict-0.3(1.7.10).jar) 
	UCHIJAA	neresources{0.1.0.ManuallyBuilt} [Not Enough Resources] (NotEnoughResources-1.7.10-0.1.0-128.jar) 
	UCHIJAA	ResourceLoader{1.3} [Resource Loader] (ResourceLoader-MC1.7.10-1.3.jar) 
	UCHIJAA	StorageDrawers{1.7.10-1.10.7} [Storage Drawers] (StorageDrawers-1.7.10-1.10.7.jar) 
	UCHIJAA	StorageDrawersBop{1.7.10-1.1.1} [Storage Drawers: Biomes O' Plenty Pack] (StorageDrawers-BiomesOPlenty-1.7.10-1.1.1.jar) 
	UCHIJAA	supercraftingframe{1.7.10.3} [Super Crafting Frame] (supercraftingframe-1.7.10.3.jar) 
	UCHIJAA	TaintedMagic{r7.6} [Tainted Magic] (Tainted-Magic-r7.6.jar) 
	UCHIJAA	thaumcraftneiplugin{@VERSION@} [Thaumcraft NEI Plugin] (thaumcraftneiplugin-1.7.10-1.7a.jar) 
	UCHIJAA	thaumicdyes{1.5.1} [Thaumic Dyes] (Thaumic-Dyes-[1.7.10] 1.5.1-0.jar) 
	UCHIJAA	ThaumicExploration{0.6.0} [Thaumic Exploration] (ThaumicExploration-1.7.10-1.1-53.jar) 
	UCHIJAA	ThaumicHorizons{1.1.9} [Thaumic Horizons] (thaumichorizons-1.7.10-1.1.9.jar) 
	UCHIJAA	TiCTooltips{1.2.5} [TiC Tooltips] (TiCTooltips-mc1.7.10-1.2.5.jar) 
	UCHIJAA	TMechworks{0.2.15.106} [Tinkers' Mechworks] (TMechworks-1.7.10-0.2.15.106.jar) 
	UCHIJAA	Translocator{1.1.2.16} [Translocator] (Translocator-1.7.10-1.1.2.16-universal.jar) 
	UCHIJAA	trashslot{1.0.31} [TrashSlot] (trashslot-mc1.7.10-1.0.31.jar) 
	UCHIJAA	TravellersGear{1.16.6} [Traveller's Gear] (TravellersGear-1.7.10-1.16.6.jar) 
	UCHIJAA	ultracompression{0.5.1} [Ultra Compression] (ultracompression-0.5.1.jar) 
	UCHIJAA	VeinMiner{0.35.2_1.7.10-e134bd4} [Vein Miner] (VeinMiner-1.7.10-0.35.2.487+e134bd4.jar) 
	UCHIJAA	VeinMinerModSupport{0.35.2_1.7.10-e134bd4} [Mod Support] (VeinMiner-1.7.10-0.35.2.487+e134bd4.jar) 
	UCHIJAA	veinminermodintegration{1.7.10-0.2.0} [Veinminer Mod Integration] (veinminermodintegration-0.5.1-1.7.10r22+0e0e47b.jar) 
	UCHIJAA	vending{1.2.3} [vending] (vending-v1.2.3.jar) 
	UCHIJAA	WailaHarvestability{1.1.6} [Waila Harvestability] (WailaHarvestability-mc1.7.10-1.1.6.jar) 
	UCHIJAA	wawla{1.3.1} [What Are We Looking At] (Wawla-1.0.5.120.jar) 
	UCHIJAA	wiiemc{1.0.1} [What Is Its EMC?] (WIIEMC-1.7.10-1.0.1-universal.jar) 
	UCHIJAA	witchery{0.24.1} [Witchery] (witchery-1.7.10-0.24.1.jar) 
	UCHIJAA	WitchingGadgets{1.1.10} [Witching Gadgets] (WitchingGadgets-1.7.10-1.1.10.jar) 
	UCHIJAA	McMultipart{1.2.0.345} [Minecraft Multipart Plugin] (ForgeMultipart-1.7.10-1.2.0.345-universal.jar) 
	UCHIJAA	aobd{2.9.2} [Another One Bites The Dust] (AOBD-2.9.2.jar) 
	UCHIJAA	IguanaTweaksTConstruct{1.7.10-2.1.6.163} [Iguana Tinker Tweaks] (IguanaTinkerTweaks-1.7.10-2.1.6.jar) 
	UCHIJAA	ForgeMicroblock{1.2.0.345} [Forge Microblocks] (ForgeMultipart-1.7.10-1.2.0.345-universal.jar) 
	Mantle Environment: Environment healthy.
	TConstruct Environment: Environment healthy.
	Chisel: Errors like "[FML]: Unable to lookup ..." are NOT the cause of this crash. You can safely ignore these errors. And update forge while you're at it.
	Profiler Position: N/A (disabled)
	Vec3 Pool Size: 0 (0 bytes; 0 MB) allocated, 0 (0 bytes; 0 MB) used
	Player Count: 0 / 8; []
	Type: Integrated Server (map_client.txt)
	Is Modded: Definitely; Client brand changed to 'fml,forge'
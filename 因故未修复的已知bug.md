* ## 原版当体力小于合击法术所消耗的MP的时候 只要符合其他合击条件 依然可以合击 而且还不扣血

#### 发现者：[@PalAlexx](../../../PalAlexx)
#### 暂定解决方案：因影响游戏性选择不修复，留补丁于此，有需求者自取
<details>
<summary>补丁</summary>
<p>

```patch
From e62bce3a30a138d11dce7f8ec704977ff0e76013 Mon Sep 17 00:00:00 2001
From: PalAlexx <47782892+PalAlexx@users.noreply.github.com>
Date: Sat, 22 Mar 2025 20:21:51 +0800
Subject: [PATCH] When a player uses CoopMagic, it should check if the
 remaining HP is greater than the MP consumed by the spell.

diff --git a/fight.c b/fight.c
index 3baa9b1..02b9653 100644
--- a/fight.c
+++ b/fight.c
@@ -3368,7 +3368,8 @@ PAL_BattlePlayerValidateAction(
          {
             w = gpGlobals->rgParty[i].wPlayerRole;
             g_Battle.coopContributors[i] = PAL_IsPlayerHealthy(w);
-            if( g_Battle.coopContributors[i] )
+            if( g_Battle.coopContributors[i] && 
+                gpGlobals->g.PlayerRoles.rgwHP[w] >= gpGlobals->g.lprgMagic[gpGlobals->g.rgObject[wObjectID].magic.wMagicNumber].wCostMP)
                iTotalHealthy ++;
          }
          if( iTotalHealthy <= 1 )
@@ -3859,6 +3860,7 @@ PAL_BattlePlayerPerformAction(
 #endif
       wObject = PAL_GetPlayerCooperativeMagic(gpGlobals->rgParty[wPlayerIndex].wPlayerRole);
       wMagicNum = gpGlobals->g.rgObject[wObject].magic.wMagicNumber;
+      WORD wCostMP = gpGlobals->g.lprgMagic[wMagicNum].wCostMP;
 
       sTarget = FIGHT_DetectMagicTargetChange(wMagicNum, sTarget);
 
@@ -3958,8 +3960,10 @@ PAL_BattlePlayerPerformAction(
             continue;
 #endif
 
-         gpGlobals->g.PlayerRoles.rgwHP[gpGlobals->rgParty[i].wPlayerRole] -=
-            gpGlobals->g.lprgMagic[wMagicNum].wCostMP;
+         if ( gpGlobals->g.PlayerRoles.rgwHP[gpGlobals->rgParty[i].wPlayerRole] >= wCostMP)
+         {
+             gpGlobals->g.PlayerRoles.rgwHP[gpGlobals->rgParty[i].wPlayerRole] -= wCostMP;
+         }
 
          if ((SHORT)(gpGlobals->g.PlayerRoles.rgwHP[gpGlobals->rgParty[i].wPlayerRole]) <= 0)
          {
diff --git a/uibattle.c b/uibattle.c
index 63a815e..f856eb0 100644
--- a/uibattle.c
+++ b/uibattle.c
@@ -287,10 +287,12 @@ PAL_BattleUIIsActionValid(
 
 --*/
 {
-   WORD     wPlayerRole, w;
+   WORD     wPlayerRole, w, wObject, wMagicNum;
    int      i;
 
    wPlayerRole = gpGlobals->rgParty[g_Battle.UI.wCurPlayerIndex].wPlayerRole;
+   wObject = PAL_GetPlayerCooperativeMagic(wPlayerRole);
+   wMagicNum = gpGlobals->g.rgObject[wObject].magic.wMagicNumber;
 
    switch (ActionType)
    {
@@ -331,7 +333,8 @@ PAL_BattleUIIsActionValid(
          for (i = 0; i <= gpGlobals->wMaxPartyMemberIndex; i++)
             if (PAL_IsPlayerHealthy(gpGlobals->rgParty[i].wPlayerRole))
                healthyNumber++;
-         return PAL_IsPlayerHealthy(wPlayerRole) && healthyNumber > 1;
+         return PAL_IsPlayerHealthy(wPlayerRole) && 
+             healthyNumber > 1 && gpGlobals->g.PlayerRoles.rgwHP[wPlayerRole] >= gpGlobals->g.lprgMagic[wMagicNum].wCostMP;
       }
 #endif
       break;
```
</p>
</details>
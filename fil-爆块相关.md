#fil爆块相关


` 	blockReward := big.Mul(st.ThisEpochReward, big.NewInt(params.WinCount))  `  
 	`blockReward = big.Div(blockReward, big.NewInt(builtin.ExpectedLeadersPerEpoch))  `  
 	`totalReward = big.Add(blockReward, params.GasReward)  `  
        `st.TotalMined = big.Add(st.TotalMined, blockReward)  `  
 	`// Cap the penalty at the total reward value.  `  
 	`penalty = big.Min(params.Penalty, totalReward)  `  
 	`// Reduce the payable reward by the penalty.  `  
 	`rewardPayable := big.Sub(totalReward, penalty)  `  

        获得奖励=本轮奖励*wincount/5+gas奖励-处罚
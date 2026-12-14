Function Main
    Declare String community, waterPointId, safetyRisk, another
    Declare Integer peopleAffected, daysUnavailable, score, peoplePoints, riskPoints, downtimePoints, alternativePoints
    Declare Boolean hasSafeAlternative

    Assign another = "YES"
    While another = "YES"
        Output "Enter the community or chiefdom:"
        Input community
        Output "Enter the water-point ID:"
        Input waterPointId
        Output "Enter people affected:"
        Input peopleAffected
        Output "Enter days unavailable:"
        Input daysUnavailable
        Output "Enter safety risk: NONE, POSSIBLE, or CONFIRMED:"
        Input safetyRisk
        Output "Is there a confirmed safe alternative? TRUE or FALSE:"
        Input hasSafeAlternative
        If peopleAffected < 0 or daysUnavailable < 0
            Output "Invalid input: people and days cannot be negative."
        Else
            If peopleAffected >= 500
                Assign peoplePoints = 35
            Else
                If peopleAffected >= 200
                    Assign peoplePoints = 25
                Else
                    If peopleAffected >= 50
                        Assign peoplePoints = 15
                    Else
                        Assign peoplePoints = 5
                    End
                End
            End
            If safetyRisk = "CONFIRMED"
                Assign riskPoints = 30
            Else
                If safetyRisk = "POSSIBLE"
                    Assign riskPoints = 15
                Else
                    Assign riskPoints = 0
                End
            End
            If daysUnavailable > 30
                Assign downtimePoints = 20
            Else
                If daysUnavailable >= 8
                    Assign downtimePoints = 15
                Else
                    If daysUnavailable >= 2
                        Assign downtimePoints = 10
                    Else
                        Assign downtimePoints = 5
                    End
                End
            End
            If hasSafeAlternative = True
                Assign alternativePoints = 0
            Else
                Assign alternativePoints = 15
            End
            Assign score = peoplePoints + riskPoints + downtimePoints + alternativePoints
            Output "Water-point report processed for " & community & " / " & waterPointId
            Output "Priority score: " & score
            If score >= 75
                Output "Priority: CRITICAL - refer immediately."
            Else
                If score >= 55
                    Output "Priority: HIGH - refer within 48 hours."
                Else
                    If score >= 30
                        Output "Priority: MEDIUM - schedule within 7 days."
                    Else
                        Output "Priority: LOW - monitor or use routine maintenance."
                    End
                End
            End
        End
        Output "Enter another report? YES or NO:"
        Input another
    End
End


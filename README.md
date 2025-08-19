var config = {
  LOG: false,
  EXCLUSIONS_LIST: "Auto Excluded Placements",
  IMPRESSION_THRESHOLD: 0,
  DAYS_TO_CHECK: 30,
  EXCLUDE_TERMS: [
    ".xyz",
    ".space",
    ".work",
    ".game",
    ".bio"
  ],
  IGNORE_TERMS: [
    "steam",
    "edu",
    "gov"
  ],
  MATCH_MODE: 'CONTAINS', // Choose 'ENDS_WITH' or 'CONTAINS'
  PLACEMENT_TYPES: ['WEBSITE', 'MOBILE_APPLICATION'], // Choose 'WEBSITE', 'MOBILE_APPLICATION’ or both
  CAMPAIGN_TYPES: ['DISPLAY', 'DEMAND_GEN'] // Choose 'DISPLAY', 'DEMAND_GEN' or both
};



// Don't change anything under this line. Altering code below this point may affect the script's functionality.

function main() {
  var excludedPlacements = 0;
  var checkedPlacements = 0;
  var ignoredPlacements = 0;
  var excludedPlacementUrls = [];

  // Calculate the date range for the report
  var today = new Date();
  var startDate = new Date(today.getTime() - (config.DAYS_TO_CHECK * 24 * 60 * 60 * 1000));
  var formattedToday = Utilities.formatDate(today, AdsApp.currentAccount().getTimeZone(), "yyyyMMdd");
  var formattedStartDate = Utilities.formatDate(startDate, AdsApp.currentAccount().getTimeZone(), "yyyyMMdd");

  Logger.log("Date range for the report: " + formattedStartDate + " to " + formattedToday);

  // Query for website and mobile application placements
  var query = "SELECT campaign.id, ad_group.id, group_placement_view.target_url " +
              "FROM group_placement_view " +
              "WHERE group_placement_view.placement_type IN ('" + config.PLACEMENT_TYPES.join("', '") + "') " +
              "AND metrics.impressions > " + config.IMPRESSION_THRESHOLD + " " +
              "AND segments.date BETWEEN '" + formattedStartDate + "' AND '" + formattedToday + "' " +
              "AND campaign.advertising_channel_type IN ('" + config.CAMPAIGN_TYPES.join("', '") + "')";

  Logger.log("Query: " + query);

  var report = AdsApp.report(query);
  var rows = report.rows();

  if (!rows.hasNext()) {
    Logger.log("No rows returned from the report. This could be due to:");
    Logger.log("1. The data range: " + formattedStartDate + " to " + formattedToday);
    Logger.log("2. The impression threshold: " + config.IMPRESSION_THRESHOLD);
    Logger.log("3. The placement types: " + config.PLACEMENT_TYPES.join(", "));
    Logger.log("4. The campaign types: " + config.CAMPAIGN_TYPES.join(", "));
  } else {
    while (rows.hasNext()) {
      var row = rows.next();
      var placementUrl = row['group_placement_view.target_url'];
      var campaignId = row['campaign.id'];
      var adGroupId = row['ad_group.id'];
      checkedPlacements++;

      if (shouldExcludePlacement(placementUrl)) {
        try {
          excludePlacement(campaignId, adGroupId, placementUrl);
          excludedPlacements++;
          excludedPlacementUrls.push(placementUrl);
          Logger.log("Excluded placement: " + placementUrl);
        } catch (e) {
          Logger.log("Error excluding placement: " + e.message);
        }
      }
    }

    // Log the total number of checked, excluded, and ignored placements
    Logger.log("Total placements checked: " + checkedPlacements);
    Logger.log("Total placements excluded: " + excludedPlacements);
    Logger.log("Total placements ignored: " + ignoredPlacements);
    Logger.log("Excluded Placements: " + excludedPlacementUrls.join(", "));
  }
}

function shouldExcludePlacement(url) {
  var lowerUrl = url.toLowerCase();
  
  for (var j = 0; j < config.IGNORE_TERMS.length; j++) {
    if (lowerUrl.includes(config.IGNORE_TERMS[j].toLowerCase())) {
      Logger.log("Ignored placement due to match with ignore term: " + config.IGNORE_TERMS[j] + " for URL: " + lowerUrl);
      return false; // Ignore this URL
    }
  }

  for (var i = 0; i < config.EXCLUDE_TERMS.length; i++) {
    var excludeTerm = config.EXCLUDE_TERMS[i].toLowerCase();
    var match = false;

    if (config.MATCH_MODE === 'ENDS_WITH') {
      match = lowerUrl.endsWith(excludeTerm);
    } else {
      match = lowerUrl.includes(excludeTerm);
    }

    if (match) {
      Logger.log("Matched exclude term: " + excludeTerm + " for URL: " + lowerUrl);
      return true; // Exclude this URL
    }
  }

  return false; // Do not exclude
}

function excludePlacement(campaignId, adGroupId, placementUrl) {
  var campaignIterator = AdsApp.campaigns().withIds([campaignId]).get();
  if (campaignIterator.hasNext()) {
    var campaign = campaignIterator.next();
    var adGroupIterator = campaign.adGroups().withIds([adGroupId]).get();
    if (adGroupIterator.hasNext()) {
      var adGroup = adGroupIterator.next();
      // Use the URL to directly exclude it
      adGroup.display().newPlacementBuilder().withUrl(placementUrl).exclude();

      // Add the placement to a placement exclusion list
      var excludedPlacementList = selectExclusionsList(config.EXCLUSIONS_LIST);
      if (excludedPlacementList) {
        excludedPlacementList.addExcludedPlacement(placementUrl);
        Logger.log("Added placement to exclusion list: " + placementUrl);
      }
    } else {
      Logger.log("Ad group not found: " + adGroupId);
    }
  } else {
    Logger.log("Campaign not found: " + campaignId);
  }
}

function selectExclusionsList(name) {
  var listIterator = AdsApp.excludedPlacementLists().withCondition("Name = '" + name + "'").get();
  if (listIterator.hasNext()) {
    return listIterator.next();
  } else {
    return AdsApp.newExcludedPlacementListBuilder().withName(name).build();
  }
}
